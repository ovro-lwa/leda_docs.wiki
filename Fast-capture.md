(From Ryan)

Hey Hugh!

You may perform fengine captures with the following commands on ledaovro headnode:

cd ~/rmonroe

fab start_feng

Which will capture fullband 25s of data, after shutting down everything, starting a new correlator instance, etc.

digital gains are set with the rest of the ROACH esttings with the following two commands: (~/rmonroe/fabfile.py:263)

@task
@runs_once
def program_fpgas():
    """ program and configure fpgas """
    os.system('python ~/leda_server/control/roach_control/l512_program.py leda')
    os.system('python ~/leda_server/control/roach_control/l512_configure.py leda')

So edit the config to change those gains.

Output (for your application) is defined in ~/rmonroe/fengineGrabber_gpuNodes_saveQuit.sh.  That file is deployed to all headnodes by a script called in the fabfile

Question:  

Do applications in the LEDA pipeline send lock signals to these data buffers?  How do they know what data has been read and what data is available?  I do NOT start dbgpu with my scripts, you would have to add those commands yourself in order to make it work, which I am unsure of if its possible (resources, conflicts, etc)

==

I request that if you want to make changes to my code, you do so in a copy of the entire directory.  It appears that all the paths that you'll care about are relative!


Hope this is useful!


Alternatively, I can do this capture for you guys, but I won't be trying very hard to get the cross-correlations to work as well.  I'll just give it a single shot and if it doesn't pan out, that's that.  The meshing of the two systems could work the first time, but it could be a huge bear to debug!


On 07/31/2017 08:57 AM, Hugh Garsden wrote:
> Hi Ryan,
>
> I wonder if we could do another fast capture run, as before, except with the gains dropped by a factor of 8. I think we get 30s on these runs and dump to /data2, which has some space.
>
> We also want to get correlator data, which means switching the disk writing on at the same time as the capture (or immediately before the capture starts). The commands for the disk writing are:
>
> python ~/leda_server/control/server_control/dbdisk_control.py start /data2	# Start writing
> python ~/leda_server/control/server_control/dbdisk_control.py stop		# Stop writing
>
>
> Do you have some time to do this? Thanks,
>
>      Hugh
>
>
>> On Jun 6, 2017, at 8:07 PM, Lincoln Greenhill <lgreenhill@cfa.harvard.edu> wrote:
>>
>> Hi Ryan,
>>
>> Would you please make the changes and execute as planned?
>>
>> Data should be stored on /data2 on the GPU nodes.  The disks have 400-500 GB free, each.  I'll move data around after the collect the first nighttime set.
>>
>> Best,
>>
>> Lincoln
>>
>>
>> On 6/6/17 19:24, Danny Price wrote:
>>> Edit lines 31 and 44 in:
>>> leda@ledaovro:~/leda_server/leda_config/leda_config$ vim roach_config_leda_obs.py
>>> If you change that file you need to do
>>> leda@ledaovro:~/leda_server/leda_config$ sudo python setup.py install
>>> Then reprogram using:
>>> leda@ledaovro:~/leda_server/control/roach_control$ python l512_configure.py [leda]
>>> Check with Ryan / Hugh in case this has been changed!
>>> - Danny
>>> On Tue, Jun 6, 2017 at 12:10 PM, Lincoln Greenhill <lgreenhill@cfa.harvard.edu <mailto:lgreenhill@cfa.harvard.edu>> wrote:
>>>    Hi Danny,
>>>    Where are the ADC16's HMCAD digital gains set?  I would like to obtain fast
>>>    capture data w/ a 2x lower gain.
>>>    Best,
>>>    L.
>>>    --     Lincoln J. Greenhill               Harvard-Smithsonian CfA
>>>    Office: 1 617-495-7194 <tel:1%20617-495-7194>         60 Garden St, Mail Stop 42
>>>    Cell: 1 650 722-7798 <tel:1%20650%20722-7798>         Cambridge, MA 02138
>>>    FAX: 1 617-495-7345 <tel:1%20617-495-7345> greenhill@cfa.harvard.edu
>>>    <mailto:greenhill@cfa.harvard.edu>
>>>    Skype:      ljgreenhill www.cfa.harvard.edu/~lincoln
>>>    <http://www.cfa.harvard.edu/%7Elincoln>
>>> -- 
>>> Danny Price | dancpr@berkeley.edu <mailto:dancpr@berkeley.edu>| +1 617-386-3700
>>
>> -- 
>> Lincoln J. Greenhill               Harvard-Smithsonian CfA
>> Office:     1 617-495-7194         60 Garden St, Mail Stop 42
>> Cell:       1 650 722-7798         Cambridge, MA 02138
>> FAX:        1 617-495-7345         greenhill@cfa.harvard.edu
>> Skype:      ljgreenhill            www.cfa.harvard.edu/~lincoln
>



The file you'll want to modify is

ledaovro:/home/leda/rmonroe/fengineGrabber_gpuNodes.sh

Please compare to

ledaovro1:/home/leda/start_correlator_pipeline.sh

where the pipeline components are initiated from the tail down towards the head, with dbgpu being first.

