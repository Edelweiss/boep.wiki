# Aktuelle BOEP erstellen
- (archive/latest.html correct)
Wurde die Komplett-Liste vom letzen Lauf abschließend als Vergleichsdatei für spätere Läufe im Ordner archive unter latest.html abgelegt? Falls nicht:
```
cd ~/projects/boep

vimdiff ListeDerKorrekturen_komplett.html archive/latest.html
vimdiff ListeDerKorrekturen_komplett_dclp.html archive_dclp/latest.html

cp ListeDerKorrekturen_komplett.html archive/latest.html
cp ListeDerKorrekturen_komplett_dclp.html archive_dclp/latest.html
```
- idp.data up-to-date
```
update_git_repositories
```
- SDS mounted
```
ll /Volumes/sd18K003/www/
```
- neue BOEP erstellen
```
cd ~/projects/boep
./scan
./scan_dclp
```
# Einen früheren Lauf simulieren

Zu einem früheren Stand zurückkehren mit dem start-boep-Befehl eine komplette Liste erstellen lassen, die dann als Vergleichdatei latest.html für den 

```
cd ~/projects/xWalk/data/idp.data/papyri/master_readonly
git checkout "`git rev-list master  -n 1 --first-parent --before=2022-11-02;2D;2D`"


cd ~/projects/boep
java -Xms1G -Xmx2G net.sf.saxon.Transform -o:ListeDerKorrekturen_komplett.html -it:BOEP -xsl:start-boep.xsl apparatus-style=ddbdp leiden-style=ddbdp
cp ListeDerKorrekturen_komplett.html archive/latest.html

cd ~/projects/xWalk/data/idp.data/papyri/master_readonly
git checkout master

cd ~/projects/boep
./scan

```
