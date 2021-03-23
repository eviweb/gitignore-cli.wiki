# Foreword
As specified in the [README](https://github.com/eviweb/gitignore-cli/blob/master/README.md) file, the architecture of this project is grandly inspired by the [git-flow project](https://github.com/nvie/gitflow)    

# Install
Please refer to the [README](https://github.com/eviweb/gitignore-cli/blob/master/README.md) file.
      
# How to use
To run a command run ``git ignore COMMAND [OPTIONS]``, where _COMMAND_ is one of the commands described below and _OPTIONS_ are the command related options.     
This tool provides the following commands :     
*    [help](wiki/help---usage) : displays the help message    
*    [version](wiki/version---usage) : displays the tool version    
*    [update](wiki/update---usage) : updates the tool and its submodules to their last up to date version     
*    [list](wiki/list---usage) : lists all available ignore patterns     
*    [see](wiki/see---usage) : displays the content of one or more patterns     
*    [create](wiki/create---usage) : creates a git ignore file     
*    [remove](wiki/remove---usage) : removes a git ignore file     
*    [add](wiki/add---usage) : adds ignore patterns to an existing ignore file      
*    [delete](wiki/delete---usage) : deletes ignore patterns from an existing ignore file      
*    [refresh](wiki/refresh---usage) : refreshes some already set ignore patterns in an existing ignore file      
*    [register](wiki/register---usage) : registers a local repository of ignore patterns      
*    [unregister](wiki/unregister---usage) : unregisters a local repository of ignore patterns      
*    [edit](wiki/edit---usage) : open an existing git ignore file with the default editor     
*    [view](wiki/view---usage) : display the content of an existing git ignore file      
     
# Information
During the first use, a subfolder `./config` is created under the root directory of your local `gitignore-cli`.     
This folder is used to host some configuration files.     
Config files, just like the config folder itself, are not tracked by git.    
