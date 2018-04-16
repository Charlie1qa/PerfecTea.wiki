1. Assessment of the responsiveness of the application in the context of the
task / environment.

The GUI to reponse should be close to real time for smooth and easy use. most of the actual systems operation however can be fairly lenient as despite our opinions tea is not critical to survival.As under normal circumstances water doesn't cool faster than about 5 degrees in a minute. 

2. Overall latency permitted between physcial event and output (control output
or display of data).

As under normal circumstances water doesn't cool faster than about 5 degrees in a minute. so our latancy could be about 10 seconds

3. What is the sampling rate?

every second would be an ideal as it would allow good resolution in measurements . the main points of interest are at 60 and 80  degrees which are the main temperature measurements mentioned to the British standards institute in their paper on what makes the perfect cup of tea. as the experiment bellow shows water on average will take several minutes between several degrees five degree changes.

http://jwilson.coe.uga.edu/EMT668/EMAT6680.2003.Su/Daly/write_ups/WR_12/Asmt_12.htm 


4. What bus protocol should be used (I2C, SPI, ...) and why?

WE are using the I2C to for our real time clock to allow the realtime clock to maintatin the systems clock while the system isn't powered. we also use a one wire interface to communicate with the temperature probe as it is the only communication which is supported by the probe.

5. How many channels?

Single I2C channel and single 1 wire interface.

6. Low level implementation: kernel or userspace and why?

Userspace as Qt was used to write the GUI.

7. Data flow from hardware to GUI to output with data formats, latencies,
processing and conversions.

see wiki.

8. Buffering of data: how many samples?

Buffering not necessary as data trends are not analysed 

9. How does the buffering impact on the realtime performance and how much
latency is introduced?

N/A

10. Postprocessing of data and how that introduces latencies / processor load?

no classical postprocessing was necessary in the execution of this project. 

11. How many threads are needed and/or how can the load be distributed to
allow a responsive application?

Two threads one to continue updating the clock on the title screen and the rest just runs the main code.

12. How to implement the GUI? Permitted refresh rate and latency resulted
from it.

Qt creator was used to implement the GUI, 0.3s latency is our aim in order to make the GUI not feel clunky and slow.

13. Structure of the software in classes, associated unit tests to turn it into
reliable software

yes

14. Team structure: which roles in a team of 3 and how equal contributions
are guaranteed?
* Karolis Borodicas: Software and GUI
* Charlie Owens: Electronics and Github
* Martin Cusack: Mechanical and Wiki

15. How much time is allocated to hard, software and debugging and how is
this interleaved?

each team member were responsible for their own parts the project and were trusted as mature individuals to allocate their own time

16. Which version control software is used? How are releases / milestones
done and numbered?

Github was used to mange version control with only one branch used as the Project was not large enough to merit another branch.

17. What is the release strategy / publication / publicity? How is that measured
and deemed to be successful?

We have a twitter account on which we publicise our release date

18. Measurement of success of the application in the context of the problem
given and evaluation of it.

At the end of the day if you like our cup of tea we'll consider it a success.
