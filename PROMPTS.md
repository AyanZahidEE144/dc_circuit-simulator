# PROMPTS.md-file
PROJECT INFORMATION:
PROJECT NAME: DC Circuit Simulator
WEEK2:
DESCRIPTION:
WEB-Based DC CIRCUIT simulator design to solve electrical using Nodal analysis
...)DEBUGGING AND IMPROVEMENT:
I had done multiple changes in this project as first I faced a challenge of resistor value and dc source value and then placement and adjusment of wires and changing their values.It was improved as i test,reviewed,and correct several time to improve the overall quality and accuracy of the simulator.
TECHNOLOGIES USED:
.)HTML
.)CSS
.)Java Script
AL TOOL USED:
CHATGPT: used for project development,code generation
Gemini:used for animation and developing front end of project
WEEK3:
PROMPT 3:
I had done some more improvements in this project like adding undo,delete, light and dark themes, as well as zooming in and out feature and I had add some AC sources as an improvement.I had also add the undo option for the users.I want to make a few more improvements to my existing DC Circuit Simulator. First, I want an option to change the polarity of the DC voltage source so that I can choose whether the positive (+) terminal should be at the top or the bottom and reverse it whenever I want without deleting and adding the source again. The polarity change should also work correctly in the actual circuit simulation and calculations. Another thing I want to improve is the component connection process. Currently, whenever I add a new component, I have to go back to the toolbox, select the Wire tool, and connect it manually. I want this process to be automatic, so when I place two resistors next to each other with their terminals properly aligned, they should connect automatically. The same should happen when I place a voltage source next to a resistor or add other components that can be connected. I don't want to keep selecting the Wire tool every time I introduce a new component. However, make sure that automatic connections are created only when the terminals are actually aligned and should be connected, not simply because two components are close to each other. I also want to add a circuit error detection feature that checks the connections before showing the simulation results. For example, if the circuit has no ground connection, it should display a message saying "Ground connection is missing." If a resistor is not connected, it should identify the exact resistor, such as "R1 is not connected" or "R2 is not connected." Similarly, it should detect other unconnected components, incomplete wires, and any connection problems that could affect the calculations. If there are multiple errors, I want all of them to be displayed clearly so that I can understand where the problem is and fix it easily. The simulator should not show incorrect results when the circuit is incomplete or improperly connected; it should first check the circuit and only display the calculated answers when everything is valid. Also, please keep the existing design, layout, toolbox, and all the features that are already working. I don't want a completely new design or unnecessary changes to the interface. Just add these improvements to the current project without breaking anything that is already implemented. Please make sure the new features are properly tested and working before giving me the final file. My main aim is to make the simulator easier to use, with automatic connections, adjustable voltage source polarity, and clear error messages whenever something is wrong with the circuit.
RESULT:WORKED
TECHNOLOGIES USED:
.)HTML
.)CSS
.)JAVA SCRIPT
AI TOOLS USED:
Gemini: used for animation and developing and adding features 
