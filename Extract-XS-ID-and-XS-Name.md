```python
import os

#Change directory to where test_repo is cloned to
os.chdir('c:\\workspace\\git_clones\\test_repo_fun')

#HEC RAS Utilities
from rascontrol import rascontrol
from parserasgeo import parserasgeo

#intilize the controller
rc = rascontrol.RasController(version='507')

#Open Project
rc.open_project(r"C:\workspace\CherryField_RAS_Model\Cherryfield_ME.prj")

#Get the current geometry file
geom_file = rc.get_current_geom()

#Parse the geometry
geo = parserasgeo.ParseRASGeo(geom_file)

#Extract XS
xs_list = geo.extract_xs()

#iterate through xs_list
for xs in geo_list:
    try:
        print(xs.header.xs_id, xs.name.name.strip())
    except:
       print(xs.header.xs_id)
```

