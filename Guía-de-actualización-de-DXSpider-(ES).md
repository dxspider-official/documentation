# Guía de actualización de DXSpider a la última build de Mojo

Esta guía está destinada a SYSOPs que ya disponen de una instalación de DXSpider. Se puede realizar la actualización manualmente o utilizar el script automático.

Los ejemplos usan `/spider` como ruta de acceso a la instalación y `sysop` como usuario habitual. Compruebe siempre los valores reales de su equipo.

## Método 1. Actualización manual

### 1. Instalar los paquetes necesarios

En Debian, Ubuntu, Raspberry Pi OS y distribuciones derivadas, acceda como administrador:

```bash
sudo -i
apt-get update
apt-get install perl git rsync curl iproute2 gzip procps build-essential cpanminus libssl-dev zlib1g-dev
```

Instale los paquetes Perl disponibles. El siguiente bucle permite continuar si algún paquete no existe en su distribución (ejecútelo en bash):

```bash
for pkg in libtimedate-perl libnet-telnet-perl libcurses-perl libdigest-sha-perl \
    libdata-dumper-simple-perl libjson-perl libmojolicious-perl \
    libdata-structure-util-perl libmath-round-perl libev-perl \
    libjson-xs-perl libnet-cidr-lite-perl libdbi-perl libdbd-sqlite3-perl \
    libhtml-parser-perl libio-socket-inet6-perl libarchive-zip-perl \
    libmailtools-perl libwww-perl libio-pty-perl libauthen-sasl-perl \
    libnet-smtp-ssl-perl libemail-sender-perl; do
    apt-get install -y "$pkg" || echo "Revisar paquete: $pkg"
done
```

Si algún módulo no está disponible mediante APT, utilice `cpanm`. Este bloque comprueba todos los módulos requeridos por el actualizador e instala únicamente los que faltan:

```bash
for module in EV Mojolicious JSON JSON::XS Data::Structure::Util Math::Round \
    Net::CIDR::Lite DBI DBD::SQLite Date::Parse HTML::Parser \
    IO::Socket::INET6 Archive::Zip Curses Mail::Internet Digest::SHA \
    LWP::UserAgent LWP::Parallel::UserAgent DB_File IO::Pty \
    Authen::SASL Net::SMTP::SSL Email::Sender; do
    perl -M"$module" -e 1 2>/dev/null || cpanm "$module" || break
done
```

Compruebe que dispone de Perl 5.16.1 o posterior y Mojolicious 7.26 o posterior:

```bash
perl -e 'die "Perl demasiado antiguo\n" if $] < 5.016001'
perl -MMojolicious -e 'Mojolicious->VERSION(7.26)'
```

#### Dependencias de DXSSH

Prepare las dependencias de SSH como parte de la actualización, de acuerdo con los requisitos de DXSpider Manager 2.0-rc35 o posterior:

| Dependencia | Versión mínima | Paquete en Debian / Ubuntu / Raspberry Pi OS |
| --- | --- | --- |
| libssh (biblioteca nativa, `libssh.so.4`) | 0.10.6 | `libssh-4` |
| FFI::Platypus (módulo Perl) | 2.00 | `libffi-platypus-perl` |
| Mojolicious (ya requerido anteriormente) | 7.26 | `libmojolicious-perl` |

La instalación de estas dependencias no habilita SSH, no modifica los listeners ni afecta a Telnet. DXSSH utiliza su propio gateway; no instale OpenSSH Server ni libssh2 para este fin.

Si las dependencias no están ya instaladas y funcionando con las versiones requeridas, ejecute como administrador:

```bash
apt-get install libssh-4
apt-get install libffi-platypus-perl
```

Si el paquete nativo de FFI::Platypus no está disponible o su versión es inferior a 2.00, instálelo mediante CPAN:

```bash
apt-get install build-essential pkg-config libffi-dev cpanminus
cpanm FFI::Platypus
```

Resuelva cualquier error del gestor de paquetes antes de continuar. Para el Perl del sistema, ejecute `cpanm` como root. Si DXSpider utiliza una instalación de Perl personalizada (por ejemplo, perlbrew), instale el módulo Perl en ese entorno con su usuario propietario habitual. FFI::Platypus::Buffer y FFI::Platypus::Memory están incluidos en la distribución de FFI::Platypus.

En distribuciones basadas en RPM (Fedora, Rocky Linux, AlmaLinux), los paquetes SSH equivalentes son `libssh` y `perl-FFI-Platypus`. Si el paquete Perl nativo no está disponible o es demasiado antiguo, la alternativa mediante CPAN requiere `gcc`, `make`, `perl-devel`, `pkgconf-pkg-config`, `libffi-devel` y `perl-App-cpanminus`. Utilice el gestor de paquetes de la distribución para las demás dependencias de DXSpider.

CPAN no instala ni sustituye la biblioteca nativa libssh. Si su distribución no puede proporcionar libssh 0.10.6 o posterior, utilice una distribución compatible o un paquete compatible de una fuente de confianza. No omita las comprobaciones de versión.

Antes de continuar, verifique las dependencias con el mismo usuario, intérprete Perl y entorno utilizados para ejecutar DXSpider (sustituya `sysop` si es necesario). La siguiente comprobación valida también la biblioteca nativa instalada y puede ejecutarse aunque la build de DXSpider instalada aún no incluya el gateway SSH:

```bash
sudo -iu sysop -- perl - <<'PERL'
use strict;
use warnings;
use FFI::Platypus 2.00;
use FFI::Platypus::Buffer ();
use FFI::Platypus::Memory ();
require Mojolicious;
Mojolicious->VERSION(7.26);
my $ffi = FFI::Platypus->new(api => 2);
$ffi->lib('libssh.so.4');
my $v = $ffi->function('ssh_version', ['int'], 'string')->call(0) // '';
my ($ma, $mi, $pa) = $v =~ /\A(\d+)\.(\d+)\.(\d+)/;
die "DXSSH: requires libssh >= 0.10.6 (found $v)\n"
    unless defined($pa) && ($ma > 0 || $mi > 10 || ($mi == 10 && $pa >= 6));
die "DXSSH: libssh init failed\n"
    unless $ffi->function('ssh_init', [], 'int')->call() == 0;
no warnings 'once';
print "libssh $v; Perl $^V; Mojolicious $Mojolicious::VERSION; FFI::Platypus $FFI::Platypus::VERSION\n";
PERL
```

Una comprobación correcta muestra las versiones reales en uso.

Si alguna instalación o comprobación falla, no continúe hasta resolverla.

### 2. Configurar la base de datos de usuarios

**Importante:** Para builds superiores a 900, DB_File deja de estar soportado como backend de la base de datos de usuarios. Es obligatorio migrar a SQLite. Esta migración es un requisito indispensable para el correcto funcionamiento de DXSpider.

Identifique el usuario propietario y la ruta real:

```bash
readlink -f /spider
stat -c '%U:%G' /spider/perl/cluster.pl
```

Cambie al usuario que ejecuta DXSpider (normalmente `sysop`; sustituya el nombre si es diferente):

```bash
sudo -iu sysop
cd /spider
pwd -P
nano /spider/local/DXVars.pm
```

Añada la siguiente línea antes del `1;` final, únicamente si `$userdsn` no está ya definido:

```perl
our $userdsn = "dbi:SQLite:dbname=$root/local_data/dxusers.db";
```

Guarde el fichero. No elimine el `1;` final ni duplique la variable.

### 3. Actualizar las tareas programadas

```bash
nano /spider/local_cmd/crontab
```

Sustituya las tareas equivalentes existentes por las siguientes, cuando proceda. No duplique tareas ni elimine otras tareas propias del nodo, como las conexiones a otros clústeres.

Si dispone de una IP pública estática, la tarea programada `set/external_ip` es opcional.

```perl
# Update dynamic public IP
0,30 * * * * run_cmd('set/external_ip')

# Automatic compression debug and log files
10 0 * * * spawn("$main::root/perl/compression.pl")

# AutoUpdate Bad Lists
40 * * * * run_cmd('download http://dxspider.dxcluster.net/download/bad*')
42 * * * * run_cmd('load/badnode')
43 * * * * run_cmd('load/badspotter')
44 * * * * run_cmd('load/baddx')
45 * * * * run_cmd('load/badword')
46 * * * * run_cmd('load/badip')

# AutoUpdate USDB
0 1 * * * run_cmd('download https://ftp.w1nr.net/usdbraw.gz')
2 1 * * * spawn('/spider/perl/create_usdb.pl /spider/local_data/usdbraw.gz')
6 1 * * * run_cmd('load/usdb')
9 1 * * * spawn('rm -f /spider/local_data/usdbraw.gz')

# AutoUpdate Keps
0 2 * * * run_cmd('download http://www.amsat.org/amsat/ftp/keps/current/nasabare.txt')
2 2 * * * spawn('/spider/perl/convkeps.pl -p /spider/local_data/nasabare.txt')
6 2 * * * run_cmd('load/keps')
9 2 * * * spawn('rm -f /spider/local_data/nasabare.txt')

# AutoUpdate CTY.DAT
0 3 * * * run_cmd('download http://www.country-files.com/cty/cty.dat')
2 3 * * * run_cmd('download http://www.country-files.com/cty/wpxloc.raw')
6 3 * * * spawn("/spider/perl/create_prefix.pl")
9 3 * * * run_cmd("load/prefix")
```

### 4. Actualizar el fichero startup

```bash
nano /spider/scripts/startup
```

Elimine, si existen, las líneas que comiencen por las siguientes expresiones, independientemente del valor que tengan asignado:

```text
set/var $main::maxconnect_user
set/var $main::localhost_alias_ipv4
set/var $main::localhost_alias_ipv6
set/var @main::localhost_names
```

Conserve el resto del fichero.

### 5. Exportar la base de datos de usuarios

Antes de actualizar DXSpider, acceda a la consola del nodo con privilegios de SYSOP y ejecute:

```text
export_users
```

Espere a que finalice la exportación y compruebe que se ha generado correctamente. Conserve una copia del fichero exportado en un lugar seguro, fuera del directorio de instalación de DXSpider.

Esta exportación proporciona un mecanismo adicional de recuperación de los datos de usuario y no sustituye a la copia de seguridad completa de la instalación.

### 6. Actualizar a la última build de Mojo

Ejecute Git como propietario de la instalación, no como root (salvo que root sea realmente el usuario de DXSpider). Sitúese en el directorio de DXSpider, no en el directorio personal:

```bash
cd /spider
pwd -P
git rev-parse --show-toplevel
git remote -v
```

Compruebe que la raíz del repositorio coincide con la instalación real. Si no es un repositorio Git, utilice el método automático.

Descargue la rama `mojo` del repositorio oficial de Dirk:

```bash
git fetch git://scm.dxcluster.org/spider refs/heads/mojo
```

**Solo si falla**, utilice el repositorio alternativo:

```bash
git fetch https://github.com/EA3CV/dxspider.git refs/heads/mojo
```

Si ambos fallan, no continúe. Después de una descarga correcta:

```bash
git log -1 --oneline FETCH_HEAD
```

Antes de sustituir el código, detenga el nodo como se indica en el apartado 7 y haga una copia completa de la instalación con el nodo parado, fuera del árbol de DXSpider. Compruebe que dispone de espacio suficiente y que la copia incluye los datos y la configuración local.

**ATENCIÓN:** los siguientes comandos descartan cambios locales en los archivos versionados y sustituyen la rama local `mojo` por la revisión descargada. No utilice `git clean`, ya que podría eliminar archivos locales necesarios. Si tiene configuración o datos locales versionados, consérvelos en la copia y revise su restauración antes de arrancar.

```bash
cd /spider
git reset --hard FETCH_HEAD && git checkout -f -B mojo FETCH_HEAD
```

Verifique el resultado:

```bash
git branch --show-current
git log -1 --oneline
git status --short
```

La rama debe ser `mojo`. No continúe si Git devuelve un error. Los archivos versionados deben corresponder a la revisión descargada; los archivos locales no versionados se conservan salvo los que impidan escribir archivos versionados. Compruebe que las modificaciones de los apartados 2, 3 y 4 siguen presentes.

### 7. Reiniciar y verificar el nodo

#### Detener el nodo (antes de aplicar el cambio de código del apartado 6)

Si DXSpider funciona como servicio systemd, desde una cuenta con permisos de administrador:

```bash
sudo systemctl stop dxspider.service
sudo systemctl status dxspider.service
```

Si funciona manualmente, entre en la consola de DXSpider con privilegios de SYSOP y ejecute:

```text
shut
```

No confunda `shut` con un comando del shell de Linux. Compruebe que el nodo se ha detenido antes de continuar.

#### Comprobar DXSSH antes del arranque

Si la build actualizada incluye DXSSH, verifique el gateway como usuario de DXSpider antes de arrancar el nodo:

```bash
cd /spider
perl perl/DXSSH/gateway.pl --check
```

Esta comprobación muestra las versiones reales y valida las dependencias del gateway sin arrancar un listener SSH ni generar claves. Si la build no incluye el gateway, es suficiente la comprobación de dependencias del apartado 1. No arranque el nodo hasta resolver cualquier error.

Para configurar y utilizar SSH, consulte `README_DXSSH.es` y las guías de `docs/dxssh/` incluidas en las builds que soportan DXSSH.

#### Comprobar el arranque manual

Una vez actualizado, ejecute como usuario de DXSpider:

```bash
cd /spider/perl
/spider/perl/cluster.pl
```

Observe los mensajes de arranque. Si aparecen errores, resuélvalos antes de iniciar el servicio. Si el arranque es correcto, abra otra terminal, acceda a la consola (habitualmente `/spider/perl/console.pl`) y ejecute `shut` para detener el proceso de prueba.

#### Arranque definitivo

Si utiliza systemd, desde una cuenta con permisos administrativos:

```bash
sudo systemctl start dxspider.service
sudo systemctl status dxspider.service
```

También puede utilizar `sudo service dxspider start` si su instalación admite ese comando.

Si utiliza el arranque manual, como usuario de DXSpider:

```bash
cd /spider/perl
/spider/perl/cluster.pl
```

Acceda a la consola y compruebe la versión y build con `show/version`.

## Método 2. Actualización automática

Como alternativa al método manual, realice los apartados 3, 4 y 5 anteriores y utilice el actualizador de EA3CV, que instala dependencias, prepara una copia de seguridad y actualiza a la rama `mojo`, intentando primero el repositorio de Dirk y después GitHub.

Utilice DXSpider Manager 2.0-rc35 o posterior. Comprueba e instala las dependencias requeridas de DXSSH durante la instalación y la actualización, incluso si SSH no está habilitado. No continuará con la actualización si las bibliotecas instaladas no cumplen las versiones mínimas. Instalar estas dependencias no habilita SSH.

Repositorio: https://github.com/EA3CV/dxspider_info

Antes de ejecutarlo, averigüe la ruta real de la instalación:

```bash
readlink -f /spider
```

Si el nodo funciona manualmente, deténgalo mediante `shut` desde la consola. Si utiliza systemd y está activo, el actualizador gestiona su parada.

Acceda como root y descargue DXSpider Manager en un directorio de trabajo nuevo:

```bash
sudo -i
cd /root
mkdir dxspider-manager
cd dxspider-manager
apt-get install wget
wget -O dxspider-manager.pl https://raw.githubusercontent.com/EA3CV/dxspider_info/main/dxspider-manager.pl
chmod a+x dxspider-manager.pl
./dxspider-manager.pl
```

Si el directorio de trabajo ya existe, utilice otro nombre para evitar mezclar descargas antiguas. Si ya es root, omita `sudo -i`.

Cuando el script solicite el directorio de instalación de DXSpider, introduzca la ruta real obtenida anteriormente (por ejemplo `/home/sysop/spider`). No indique `/home/sysop` ni el directorio donde ha descargado el actualizador.

Seleccione la opción de actualización de una instalación existente y siga las instrucciones que aparecen en pantalla. Al finalizar, compruebe el arranque del nodo y su versión. No seleccione una instalación nueva.
