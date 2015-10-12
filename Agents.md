# Agents

Agents and the related classes can be found in the Agents folder. These classes are used to control single units. Agents can define their own behaviour, but they can also be issued Commands.

## The base Agent class
The base agent class is a wrapper for a Unit object, the Unit that this Agent controls. Other than that it has a reference to a Command object. This command object is the command that is currently being executed. The reference may also be null, in case no command is being executed. The Agent itself does not have any code that gets executed every frame, but the execute method of the Command object does get executed. There are subclasses of the Agent class that do have an onFrame method (for instance the WorkerAgent class).

## The Command class
In most cases it is the command class that does the actual work in controlling a unit. The command class contains a reference to the Agent class that the command was issued to. The abstract Command class contains two method definitions, the onFrame method, which is called once per frame and the replace method. The onFrame method controls the unit. The replace method is called when a UnitGroup gives a new command to the Agent. If a command is issued, but the Agent was already executing that type of command, then the command doesn't have to be replaced.