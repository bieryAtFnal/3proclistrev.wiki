Notes, 24-Aug-2020, Kurt; for Phil, John, Marco, Eric, and myself.

In our initial discussion of a development interval starting in late August 2020, we agreed to target a 3-process _listrev_ example (_listrev3P_? _3ProcListRev_?).  That is, an example system that has the three DAQModules from the _listrev_ example ([link](https://github.com/DUNE-DAQ/listrev)) running in three different processes (recall that the original example had all of them running in one process).

Here are the agreements that we reached in our discussion on 24-Aug-2020:
1. The three processes will re-use the DAQModules from the _listrev_ package.
    1. In order to transfer data between processes, dedicated DAQModules will be created to handle the inter-process communication.  
    1. ToDo: create a diagram that captures additional aspects of what we discussed.
1. The control of the processes will be manual.  The baseline plan is that th eprocesses will be started individually, by hand, and they will be given the state transition commands via their respective command-line control interfaces.
    1. The processes will be allowed to start in any order.
    1. The Configure transition should be executed on the X process first, the Y process second, and the Z process third.  (This needs to be specified.  X, Y, and Z are some combination of Generator, Reverser, and Validator.)
    1. The Start transition should be executed by the Validator process first, the Reverser process second, and the Generator process last.
    1. The Stop transition should be executed in the opposite order of the Start transition.
1. We will provide JSON configuration files for the 3 processes in the example.
1. [to be confirmed] We will defer consideration of the new configuration components and new state transitions described recently by Brett until those elements have been discussed and fully approved by the CCM group.
1. We will defer Serialization of Messages until later.
1. We will defer templated interface methods until later.
1. We will use an existing technology for the underlying transport.  We will discuss the choice for the initial technology at our next meeting.
1. We will not use a Fanout module in the Generator process, but rather have two Queues and two instances of the network-communication DAQModule.  This is in line with re-using the existing "generator" DAQModule.  We may want to explore the performance of a Fanout module sometime in the future, but that is deferred for now.