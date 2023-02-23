smack swing is a Swing-based framework containing the classic libraries

* BSAF
* Swing/X
* Minor smack-specific enhancements

# History

The initial strategy was that this project gets dumped in favor of JavaFX as soon as JavaFX is publicly available.

After the Java FX switch was done in many of our projects we decided that we do not want to rely for the future on Java FX.

Our reasons for that were:

* Compared to Swing JavaFx is handled as a third party component while Swing is part of the Jdk and requires no additional dependency.
* It is not possible to write in Java FX a component that is on a par with existing components.  Important basic functionality of the existing system is package local or otherwise out of access for user-rolled components.
* A lot of system specific dependencies that are a problem if one wants to distribute the created applications.

