Welcome to the QubeFarmMonitorUtility wiki!

# Dependencies:
    -crypto package
    -paramiko package
    -modified /usr/local/pfx/qube/bin/simplecmds/houdini.py script under Qube
    -added log out put file field to houdini's resubmit dialog on Qube
    -need to change the Cmd Template of Required Parameters to include  -v >>%(log_output_file)  too. 
     see houdini_resubmit.png
    -download log locally and check for Mantra1 frame 1 for example
    
    -need to modify maya script under /usr/local/pfx/qube/api/python/qb/gui/simplecmd.py



# Description:
The script transfers a ready scene folder to the renderfarm, and sits there and waits for the user to submit a new houdini or maya job.
The user resubmits a new job and specifies a unique log filename remote path (in ex. /home/username/myhoudiniscene/logframes1-100.txt) for this render
The script monitors the whole process with regards to the finished rendered frames and copies them accross. The script runs on a interval but the copying process
is triggered by the renderers fired on Qube farm whenever applicable.
The script afterall, can be used to facilitate the existing renderfarm account 10 quota restriction. 
Finished frames can either be copied back to home or tranfer drives dir or using ssh one could fire Qube to many computer on the network having the finished frames being copied accross
to the corresponding /transfer drives when they are finished.