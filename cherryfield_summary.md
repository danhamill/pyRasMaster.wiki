``` python
import os

#Change directory to where test_repo is cloned to
os.chdir('c:\\workspace\\git_clones\\test_repo_fun')

#HEC RAS Utilities
from rascontrol import rascontrol
from parserasgeo import parserasgeo

import pandas as pd



def get_data_from_rc(rc, profs, prof_list):
     
    df = pd.DataFrame(columns = ['profile','node','Q','min_chan_el','wse','top_width', 'velocity', 'area','reach'])
    
    rivers = rc.get_rivers()
    for riv in rivers:
        for reach in riv.reaches:
            print('river/reach', riv, reach)
            for node in reach.nodes:
                if node.node_type == '':
                    for idx in range(len(profs)):
                        prof = profs[idx]
                        prof_name = prof_list[idx]    
                        max_wse= node.value(prof, rascontrol.MAX_CH_EL)  
                        min_chan_el = node.value(prof, rascontrol.MIN_CH_EL)
                        q = node.value(prof, rascontrol.Q_TOTAL)
                        ch_vel = node.value(prof, rascontrol.VEL_TOTAL)                    
                        #ri = float(prof_name.split(' ')[0])
                        wse = node.value(prof, rascontrol.WSEL)
                        area = node.value(prof, rascontrol.AREA_CHAN)
                        t_width = node.value(prof,rascontrol.T_WIDTH)
                        df = df.append({'profile':prof_name,
                                        'node':node.node_id,
                                        'Q':q,
                                        'max_depth':max_wse,
                                        'min_chan_el':min_chan_el,
                                        'wse':wse,
                                        'top_width':t_width,
                                        'velocity': ch_vel,
                                        'area': area,
                                        'reach' : reach.name},ignore_index=True)
    return df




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

xs_name_dict = {}
#iterate through xs_list
for xs in xs_list:
    try:
        print(xs.header.xs_id, xs.name.name.strip())
        xs_name_dict.update({xs.header.xs_id: xs.name.name.strip()})
    except:
       print(xs.header.xs_id)
       xs_name_dict.update({xs.header.xs_id:""})
       
profs = rc.get_profiles()       
prof_list = [str(i).split('"')[1] for i in profs]  


df = get_data_from_rc(rc,profs,prof_list)

    
rc.force_close()

df.node = df.node.astype(int)
df['Name'] = df.node.map(xs_name_dict)


wspro_mainstem = pd.read_excel(r"C:\workspace\CherryField_RAS_Model\Analysis\1990_FIS_Data_Table.xlsx", sheet_name = 'Mainstem')
wspro_west_branch = pd.read_excel(r"C:\workspace\CherryField_RAS_Model\Analysis\1990_FIS_Data_Table.xlsx", sheet_name = 'West Branch') 
wspro_mainstem.loc[:,'WSE_NGVD88'] = wspro_mainstem['Base Flood Elevation'] - 0.63
wspro_west_branch.loc[:,'WSE_NGVD88'] = wspro_west_branch['Base Flood Elevation'] - 0.63


main_stem_compare = wspro_mainstem[['Cross Section','WSE_NGVD88','Mean Velocity', 'Width', 'Distance']]

wb_compare = wspro_west_branch[['Cross Section','WSE_NGVD88','Mean Velocity', 'Width', 'Distance']]  

wspro_merge = pd.concat([main_stem_compare, wb_compare])

wspro_merge.columns = ['Name', 'WSE_WSPRO_NGVD88', 'Velocity_WSPRO' ,' Width_WSPRO', 'Station_WSPRO']
wspro_merge.Name = wspro_merge.Name.str.upper()
df_sub = df[['Name','wse','velocity', 'top_width', 'node','reach']]
df_sub.columns = ['Name','WSE_RAS','Velocity_RAS', 'Width_RAS', 'Station_RAS','Reach']

merge = pd.merge(wspro_merge, df_sub, how='left', on='Name')

multi_col = [('','Name'), ('WSE','WSPRO_NGVD88'), ('Velocity','WSPRO'), ('Width','WSPRO'),('Station','WSPRO'), ('WSE','RAS'), ('Velocity','RAS'), ('Width','RAS'),('Station','RAS'),('Narraguagus River','Reach')]
merge.columns = pd.MultiIndex.from_tuples(multi_col)
    
merge = merge.sort_index(axis=1)
merge = merge.sort_values([('Narraguagus River','Reach'),('Station','WSPRO')])
merge.to_csv(r"C:\workspace\CherryField_RAS_Model\Analysis\wspro_ras_comparision.csv")
merge.to_excel(r"C:\workspace\CherryField_RAS_Model\Analysis\wspro_ras_comparision.xlsx")
```