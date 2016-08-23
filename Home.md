Welcome to the PBSAccountingVisualizer wiki!


This will analyze log files from the "accounting" directory under server_priv that torque uses for job accounting.


So E vs S ---- E is executed... S means submitted...


A sample output line looks as per below....

So looking at this file... this is what it tells me...

When was the job started?
8/16/2016 @ 4:47

JobID:  59522
user: dgutman
group: cci-isers
jobname:  TCGA-06-0237-01Z-00DX2
queue=batch
ctime/qtime/etime/start --- skip for now

exec_host:  it ran on hpg6-15 and used slots 8,9,10 and 11
ResourceList requested... 4 CPUS/1 node, run it on a ghp6 type node (this I define)

The stuff we are really interested in.. is the stuff at the end..
so... 
resources_used.cput: 02:17:15
resources_used.mem = 6694824kb
resources_used.vmem = 9266220
resources_used.walltime = 1:15:33


CPU Time != Walltime-- remember I requested 4 processors... so this means the job ran for a total of 1:15 minutes, but since I had more than one CPU available, I basically sped this up by ~ a factor of 2


So job #1... let's do some stats...


08/16/2016 00:04:57;S;59522.oppenheimer.neurology.emory.edu;user=dgutman group=cci-users jobname=TCGA-06-0237-01Z-00-DX2 queue=batch ctime=1471311430 qtime=1471311430 etime=1471311430 start=1471320297 owner=dgutman@oppenheimer.neurology.emory.edu exec_host=hpg6-15/8+hpg6-15/9+hpg6-15/10+hpg6-15/11 Resource_List.neednodes=1:ppn=4:ghp6 Resource_List.nodect=1 Resource_List.nodes=1:ppn=4:ghp6 Resource_List.walltime=24:00:00
08/16/2016 00:05:35;E;59482.oppenheimer.neurology.emory.edu;user=dgutman group=cci-users jobname=TCGA-06-0174-01Z-00-DX4 queue=batch ctime=1471311429 qtime=1471311429 etime=1471311429 start=1471315201 owner=dgutman@oppenheimer.neurology.emory.edu exec_host=hpg6-03/0+hpg6-03/1+hpg6-03/2+hpg6-03/3 Resource_List.neednodes=1:ppn=4:ghp6 Resource_List.nodect=1 Resource_List.nodes=1:ppn=4:ghp6 Resource_List.walltime=24:00:00 session=22553 total_execution_slots=4 unique_node_count=1 end=1471320335 Exit_status=0 resources_used.cput=02:17:15 resources_used.mem=6694824kb resources_used.vmem=9266220kb resources_used.walltime=01:25:33


