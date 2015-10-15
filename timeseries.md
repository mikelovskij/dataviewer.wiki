# Timeseries Monitor

The timeseries monitor is a very basic monitor that allows the user to plot the acquired data. 
As for all the other monitors, multiple channels can be requested and they can be plotted all in the same subplot or in separate subplots. 

Please read [basic monitors usage] in order to find informations on how to launch this monitor. 

 ***
The following is a template of configuration file that can be used to launch a timeseries monitor:
``` ini
###########################################################################
# GENERAL SETUP

[monitor]
type = timeseries ; monitor type, can be either timeseries, spectrum or spectrogram. 
duration = 200    ; duration of the displayed timeseries (in seconds)
interval = 5      ; refresh interval of the monitor

# Buffer parameters:
# Action to perform if there is a gap in the data.
# 'pad' fills the gap with the number set by the pad parameter (default is nan in this monitor).
#'raise' raises an exception (or a warning and then skips the gap)
# 'ignore' just skips the gap.
gap = 'pad' 
# pad = 0.0   	  ; Float, if gap = 'pad', fills the gap with values having this value. 

[plot]
figsize = 12,8  ; Size of the figure at the creation of the monitor (can be resized manually during the execution)
separate = True ; Plot each channel in its own subplot or instead plot all of them in the same one.

# In most cases, if a parameter is written only once, it is used for all subplots.
linewidth = 1.5 ; Line width in points, can be a float.

# Most parameters can be set as a tuple with one element per subplot. 
ylabel = (r'This is the ylabel', 'This is the other one') 

# Title and xlabel 
title = 'This is the title'
xlabel = 'This is the xlabel, math symbols can be added like this: [m$/\sqrt{\mathrm{Hz}}$]'

# Using logscale ('log') is possible, but often results in weird exceptions (works fine in the spectrum and spectrogram monitors) expecially if ylim is not set.
yscale = ('linear', 'linear') 

# If ylim is not set, the plots will be autoscaled. 
# However, if it has been set for one subplot, it has to be set for the others too.
# (None, None, True, True) keeps the autoscale enabled.  
# See http://matplotlib.org/api/axes_api.html#matplotlib.axes.Axes.set_ylim
ylim = ((-1e-5, 1e-5), (None, None, True, True))  

# Any additional parameter that is included in rcParams can be set in the ini file.
# See gwpy.plotter.rcParams for the default list of these parameters.
# Examples:
axes.titlesize = 32
axes.labelsize = 24 ; fontsize of the x and y labels
xtick.labelsize = 18 
ytick.labelsize = 18

# legend parameters
legend.fontsize = 12
# The following four parameters are automatically recognized as legend parameters:
# see http://matplotlib.org/api/legend_api.html for their meaning
bbox_to_anchor = (1.1, 1.1)loc = 'upper right'
borderaxespad = 0.1 ; the pad between the axes and legend border
ncol = 1 ; number of columns in the legend.



; save to figname every X iterations
; Note that saving the image slows down the monitor, possibly leading  to an
;increasing mismatch between plotted and online data that then leads to skipped
;frames in order to recover the mismatch.
figname = '/home/mikelovskij/als.png' ; needs to be set in order to save the plot
save_every = 5 ; number of iterations between one save and the next one


####################################################################
# LIVE CHANNELS

# Another way to have different parameters for different channels is just adding them under the channel name:
[%(ifo)s:CAL-DELTAL_EXTERNAL_DQ]  Channel name, if it begins with '%(ifo)s:' , it uses the IFO environmental variable.
linestyle = '-.' ;The style of the line, see http://matplotlib.org/api/lines_api.html;matplotlib.lines.Line2D.set_linestyle
label = 'This is a label' # If the label is not set, the name of the channel will be used as label. 

[L1:ALS-C_TRX_A_LF_OUT_DQ]
marker = '+' ; The marker that will delimit each point, see http://matplotlib.org/api/markers_api.html
markersize = 5.5 ; Size of the marker, float
color = 'limegreen' ; RGB code or color name: see http://matplotlib.org/mpl_examples/color/named_colors.hires.png
alpha = 1.0 ; trasparency of the item, float between 0 and 1.



```