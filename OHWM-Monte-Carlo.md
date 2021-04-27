```python
import pandas as pd
import numpy as np
from parserasgeo.parserasgeo import prg, prplan, prprj
from rascontrol.rascontrol import RasController
from rascontrol import rascontrol
from sklearn.linear_model import LinearRegression
def update_manning(s, geo):
    
    for xs in geo.get_cross_sections():

        n_vals = xs.mannings_n.values 
        
        chan_n_value = (n_vals[1][0], samp, n_vals[1][2])
        new_n = [n_vals[0], chan_n_value, n_vals[-1]]
        xs.mannings_n.values = new_n
        
    geo.write('C:\\workspace\\OHWM_FlowModels\\NEMJRRV\\NEMJRRV.g10')
    
    
def power_interpolate(group, xs):
    
    lu_dict = {'43':113.6,
               '76':114.1}
    
    x = np.log(group[['wse']].values)
    y = np.log(group[['Q']].values)
    
    model = LinearRegression().fit(x,y)
    res = float(np.exp(model.predict([[np.log(lu_dict[xs])]])))
    return [xs,np.round(res,1)]
    
#mannings to sample
mu = 0.03
sigma = 0.005
s = np.random.normal(mu, sigma, 1000)

geom_file = 'C:\\workspace\\OHWM_FlowModels\\NEMJRRV\\NEMJRRV.g04'
plan_file = 'C:\\workspace\\OHWM_FlowModels\\NEMJRRV\\NEMJRRV.p03'
prj_file = r"C:\workspace\OHWM_FlowModels\NEMJRRV\NEMJRRV.prj"

geo = prg.ParseRASGeo(geom_file)
pln = prplan.ParseRASPlan(plan_file)
prj = prprj.ParseRASProject(prj_file)

s = np.unique(s.round(4))

output = pd.DataFrame()
for samp in s:
 
    rc = RasController(version='507')


    samp = np.round(samp, 4)
    
    update_manning(samp, geo)
    pln.geom_files.values = ['g10']
    pln.short_id.value = 'confidence'
    pln.plan_title.value = 'OHWM-Confidence'
    pln.write(r'C:\workspace\OHWM_FlowModels\NEMJRRV\NEMJRRV.p09')
    
    # prj.add_geom_to_prj('g10')
    # prj.add_plan_to_prj('p09')
    prj.write(r"C:\workspace\OHWM_FlowModels\NEMJRRV\NEMJRRV.prj")
    rc.close()
    
    rc.open_project(r"C:\workspace\OHWM_FlowModels\NEMJRRV\NEMJRRV.prj")
    plans = rc.get_plans()
    rc.set_plan(plans[-1])

    rc.save_project()        
    rc.close_project()
    
    rc.open_project(r"C:\workspace\OHWM_FlowModels\NEMJRRV\NEMJRRV.prj")
    rc.run_current_plan()
    
    
    rc.save_project()


    profs = rc.get_profiles()
    
    x= rc.simple_xs_list()
    for y in x:
        print(y)
    
    prof_list = [str(i).split('"')[1] for i in profs] 
    
    df = pd.DataFrame(columns = ['manning_n','profile','node','Hydraulic_Radius','Q','min_chan_el','wse','top_width'])
    
    rivers = rc.get_rivers()
    for riv in rivers:
        for reach in riv.reaches:
            
            for node in reach.nodes:
                
                if node.node_id.strip() in ['76','43']:
                    for idx in range(len(profs)):
                        prof = profs[idx]
                        prof_name = prof_list[idx]
                        
                        hydr_radius= node.value(prof, rascontrol.HDYR_RADIUS)

                        min_chan_el = node.value(prof, rascontrol.MIN_CH_EL)
                        q = node.value(prof, rascontrol.Q_TOTAL)
                        
                        #ri = float(prof_name.split(' ')[0])
                        wse = node.value(prof, rascontrol.WSEL)
                        t_width = node.value(prof,rascontrol.T_WIDTH)
                        df = df.append({'manning_n':samp,'profile':prof_name,'node':node.node_id,'Hydraulic_Radius':hydr_radius,
                                        'Q':q,'min_chan_el':min_chan_el,'wse':wse,
                                        'top_width':t_width},ignore_index=True)     
    output = pd.concat([output, df])
    rc.close_project()
    rc.close()
    


# import altair as alt
# alt.data_transformers.disable_max_rows()
# alt.renderers.enable('altair_viewer')


# alt.Chart(output).mark_bar().encode(
#     x = 'Q',
#     y = 'wse',
#     facet = 'node')

output.node = output.node.str.strip()

output.to_csv(r"C:\workspace\OHWM_FlowModels\NEMJRRV\analysis\Rivanna_Monte_Carlo_Runs.csv")
res = []
for (mann, xs), group in output.groupby(['manning_n','node']):


    res.append(power_interpolate(group, xs))
    
    
final = pd.DataFrame(data = res, columns = ['xs','Q'])

gg = final.groupby('xs')

final = pd.concat([gg.Q.mean().round(1), gg.Q.sem().round(1)], axis = 1)
final.columns = ['Q', 'StandardError']

final.to_csv(r"C:\workspace\OHWM_FlowModels\NEMJRRV\analysis\Rivanna_Monte_Carlo_Results.csv")
```