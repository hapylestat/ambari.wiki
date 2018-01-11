Such modules of Ambari using python modules like resource_management, ambari_commons and etc. They r copying under site-packages context on run-time but what to do under developing conditions, to allow IDE resolve dependencies right? 



It's strict recommended to create for Ambari project Python Virtual Env and use it for development. With setting PyEnv opens new possibility to create symlinks in site-packages to modules from git tree, not too elegant but it works. Script is below: 

```cmd
@echo off

set pydir=ambari-common\src\main\python
set pydir_tests=ambari-common\src\test\python
set pydir_agent=
set pydir_server=
set libdir=Lib\site-packages

if "%1"=="help" GOTO HELP
if "%1"=="" goto HELP

set AMBARI_PROJECT_ROOT="%1"
set AMBARI_VIRTENV_ROOT="%2"

mklink /D "%AMBARI_VIRTENV_ROOT%\%libdir%\resource_management" "%AMBARI_PROJECT_ROOT%\%pydir%\resource_management"
mklink /D "%AMBARI_VIRTENV_ROOT%\%libdir%\ambari_commons" "%AMBARI_PROJECT_ROOT%\%pydir%\ambari_commons"

mklink /D "%AMBARI_VIRTENV_ROOT%\%libdir%\urlinfo_processor" "%AMBARI_PROJECT_ROOT%\%pydir%\urlinfo_processor"
mklink /D "%AMBARI_VIRTENV_ROOT%\%libdir%\ambari_simplejson" "%AMBARI_PROJECT_ROOT%\%pydir%\ambari_simplejson"
mklink /D "%AMBARI_VIRTENV_ROOT%\%libdir%\ambari_jinja2" "%AMBARI_PROJECT_ROOT%\%pydir%\ambari_jinja2"
mklink /D "%AMBARI_VIRTENV_ROOT%\%libdir%\pluggable_stack_definition" "%AMBARI_PROJECT_ROOT%\%pydir%\pluggable_stack_definition"

REM tests

mklink /D "%AMBARI_VIRTENV_ROOT%\%libdir%\mock" "%AMBARI_PROJECT_ROOT%\%pydir_tests%\mock"
mklink "%AMBARI_VIRTENV_ROOT%\%libdir%\only_for_platform.py" "%AMBARI_PROJECT_ROOT%\%pydir_tests%\only_for_platform.py"


goto EXIT
:HELP
echo symlinks.cmd ^<ambari git repo root^> ^<python virtenv root^>
:EXIT
```