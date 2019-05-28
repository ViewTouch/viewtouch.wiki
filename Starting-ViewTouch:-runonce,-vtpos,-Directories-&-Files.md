The command to run ViewTouch the first time is
`/usr/viewtouch/bin/vtpos`
The command to run ViewTouch after the first time is
`/usr/viewtouch/bin/runonce`

These 5 files are created automatically in /usr/viewtouch/dat/ the first time vtpos runs.
<ul>
<li>error_log.txt</li>
<li>media-archive.dat</li>
<li>.restart_flag</li>
<li>settings-archives.dat</li>
<li>settings.dat</li>
</ul>  

These 14 directories and 2 files are created automatically in /usr/viewtouch/dat/ the first time runonce runs.
<ul>
<li>/accounts/</li>
<li>/archive/</li>
<li>/backups/</li>
<li>/current/</li>
<li>/customers/</li>
<li>/expenses/</li>
<li>/html/</li>
<li>/labor/</li>
<li>/languages/</li>
<li>/pageexports/</li>
<li>/pageimports/</li>
<li>/stock/</li>
<li>/text/</li>
<li>/updates/</li>
<li>debuglog</li>
<li>runlog</li>
</ul>  

These directories must exist in /usr/viewtouch
<ul>
<li>bin</li>
<li>css</li>
<li>dat</li>
<li>graphics</li>
</ul>  

These directories should exist in /usr/viewtouch/dat/ and should be created if they do not exist.
<ul>
<li>/conf/</li>
<li>/screensaver/</li>
</ul>

These files at http://www.viewtouch.com/vt_data.html should be downloaded.
<ul>
<li>fastfood.ini  fees.ini  tax.ini</li>
<li>exception.dat</li>
<li>locale.dat</li>
</ul>  

These files are needed and their initial state must be downloaded.
<ul>
<li>vt_data</li>
<li>tables.dat</li>
<li>menu.dat</li>
<li>zone_db.dat</li>
</ul>

`curl http://www.viewtouch.com/vt_data -o /usr/viewtouch/bin/vt_data`
`curl http://www.viewtouch.com/tables.dat -o /usr/viewtouch/dat/tables.dat`
`curl http://www.viewtouch.com/menu.dat -o /usr/viewtouch/dat/menu.dat`
`curl http://www.viewtouch.com/zone_db.dat -o /usr/viewtouch/dat/zone_db.dat`

These files are automatically created during the use of the program if needed.
<ul>
<li>cdustrings.dat</li>
<li>employee.dat</li>
<li>exception.dat</li>
<li>inventory.dat  inventory.dat.bak  inventory.dat.bak2</li>
<li>media.dat  media.dat.bak  media.dat.bak2</li>
</ul>