# Debugging java code of org.opensha and org.gem with JDB

JDB is the Java Debugger with command-line interface similar to gdb and pdb. It can launch jvm by itself or connect to working one by tcp. In the case of debugging openquake the latter is only possible as the jvm is launched by python code.

## Setting up

In order to make jvm accept connections from debugger it should be started with special arguments (see man jdb), for example `-agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=n`. Such line makes jvm open tcp server at port 8000. Obviously, only one jvm process can hold listening socket on a single port. Therefore (taking into account that both openquake process and celeryd start jvm) depending on what do you want to debug this line should be added to either openquake's jvm or celeryd's. Turning debugger interface for jvm on and off may be simplified with the following patch:

    --- a/openquake/java.py
    +++ b/openquake/java.py
    @@ -230,7 +230,7 @@ def jvm(max_mem=None):
         if not jpype.isJVMStarted():
             max_mem = get_jvm_max_mem(max_mem)
             LOG.debug("Default JVM path is %s" % jpype.getDefaultJVMPath())
    -        jpype.startJVM(jpype.getDefaultJVMPath(),
    +        args = (
                 "-Djava.ext.dirs=%s:%s" % jarpaths,
                 # force the default Xerces parser configuration, otherwise
                 # some random system-installed JAR might override it
    @@ -239,6 +239,13 @@ def jvm(max_mem=None):
                 # "-Dlog4j.debug", # turn on log4j internal debugging
                 "-Dlog4j.configuration=file://%s" % LOG4J_PROPERTIES_PATH,
                 "-Xmx%sM" % max_mem)
    +        if os.environ.get('OQ_JDB'):
    +            args += (
    +                "-agentlib:jdwp=transport=dt_socket," \
    +                "address=8000,server=y,suspend=y",
    +            )
    +        jpype.startJVM(jpype.getDefaultJVMPath(), *args)
     
     
            # override the log level set in log4j configuration file this can't be
            # done on the JVM command line (i.e. -Dlog4j.rootLogger= is not

With this patch one may run openquake as `OQ_JDB=1 bin/openquake ...` or celeryd with the same environment variable. By default (without envvar "OQ_JDB" set to nonempty string) the jdb interface will not be enabled.

Note that debugging celery tasks requires running celeryd with only one worker process: `OQ_JDB=1 celeryd --concurency=1`.

## Workflow

Value `suspend=y` in the end of the debugger interface arguments line makes jvm stop immediately after invocation. So when debug-enabled jvm starts it prints "Listening for transport dt_socket at address: 8000" and pauses. After that jdb may be started as ``jdb -attach 8000``. When jdb shows its command prompt "main[1]" it's possible to set breakpoints and make jvm continue execution with command ``cont``.

For some reason it stops twice at the beginning showing the following information:

    main[1] cont
    >
    Exception occurred: java.lang.ClassNotFoundException (uncaught)"thread=main", java.net.URLClassLoader$1.run(), line=217 bci=72
    
    main[1] cont
    >
    Exception occurred: java.lang.ClassNotFoundException (uncaught)"thread=main", java.net.URLClassLoader.findClass(), line=222 bci=28

So it needs me to type `cont` three times to make it finally run.
