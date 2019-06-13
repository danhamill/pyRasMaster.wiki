```python
import os
import pandas as pd

os.chdir('c:\\workspace\\git_clones\\test_repo_fun')

from rascontrol import rascontrol
from parserasgeo import parserasgeo




rc = rascontrol.RasController(version='507')
rc.open_project(r"C:\Users\RDCRLDDH\Desktop\PNWORHJ8\PNWORHJ8.prj")

plans = rc.get_plans()
print('***************Plans', plans)  # returns plan names)
fname, name = rc.com_rc.Plan_GetFilename(plans[0].name)
print('fname, name', fname, name)
print('current plan file', rc._current_plan_file())

profs = rc.get_profiles()

x= rc.simple_xs_list()
for y in x:
    print(y)

prof_list = [str(i).split('"')[1] for i in profs] 

df = pd.DataFrame(columns = ['profile','node','Hydraulic_Radius','Q','max_depth','min_chan_el','wse','top_width'])

rivers = rc.get_rivers()
for riv in rivers:
    for reach in riv.reaches:
        print('river/reach', riv, reach)
        for node in reach.nodes:
            if node.node_type == '':
                for idx in range(len(profs)):
                    prof = profs[idx]
                    prof_name = prof_list[idx]
                    
                    hydr_radius= node.value(prof, rascontrol.HDYR_RADIUS)
                    max_wse= node.value(prof, rascontrol.MAX_CH_EL)  
                    min_chan_el = node.value(prof, rascontrol.MIN_CH_EL)
                    q = node.value(prof, rascontrol.Q_TOTAL)
                    print(node.value)
                    #ri = float(prof_name.split(' ')[0])
                    wse = node.value(prof, rascontrol.WSEL)
                    t_width = node.value(prof,rascontrol.T_WIDTH)
                    df = df.append({'profile':prof_name,'node':node.node_id,'Hydraulic_Radius':hydr_radius,
                                    'Q':q,'max_depth':max_wse,'min_chan_el':min_chan_el,'wse':wse,
                                    'top_width':t_width},ignore_index=True)
```