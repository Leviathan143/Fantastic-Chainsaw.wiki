In 1.11 Minecraft started using a sentinel value, Itemstack.EMPTY, to represent empty inventory slots. null had previously been used for this purpose. The sentinel helper is a feature that helps you update your mod to work with the sentinel system.
### Overview
It is composed of an automatically run component, called the Sentinel Compilation Participant(SCP); and two manually run components, called the Sentinel Issue Finder(SIF) and Sentinel Issue Patcher(SIP).  
**The SCP**  
The SCP is run every time your project is built, it flags any sentinel issues it finds with warning markers. The SCP will only run on projects targeted at MC 1.11 and above. It only runs on files that have been changed since the last build.  
**The SIF**  
The SIF must be run manually by right-clicking any collection of selected java files(Projects, source folders, packages, individual files and mixtures of the previous) in the Package Explorer and selecting Fantastic Chainsaw->1.11->Find Sentinel Issues. The SIF will then search all selected files and file collections for sentinel issues. Any issues found will be marked with warning markers.  
**The SIP**  
The SIP must be run manually by right-clicking any collection of selected java files(Projects, source folders, packages, individual files and mixtures of the previous) in the Package Explorer and selecting Fantastic Chainsaw->1.11->Fix Sentinel Issues. The SIP will then search all selected files and file collections for sentinel issues. Any issues found will be fixed.  

### Sentinel Issues
Below is a list of all situations that are considered sentinel issues by the Sentinel Helper. In all situations, if the method being invoked or field being accessed is annotated with `@Nullable` the helper will not consider the situation a sentinel issue.  
* Comparing an ItemStack to null using the `==` or `!=` operators.
* Assigning null to a field of type ItemStack.
* Returning null from a method with return type ItemStack.
* Passing null into a method as a parameter of type ItemStack.
