Parameter file (.prm) describes the analysis pipeline and parameter choices. Parameter file can be created using makeprm_() function ("makeprm" command) and it fills in the recording-specific information from the meta file, and loads the default values from "default.prm" file.

# Usage
> [vcFile_prm, vcPrompt] = makeprm_(vcFile_bin, vcFile_prb)  
> [vcFile_prm, vcPrompt] = makeprm_(vcFile_bin, vcFile_prm)  
> [vcFile_prm, vcPrompt] = makeprm_(vcFile_bin, vcFile_prb, fAsk, vcFile_template)  

## Input
* vcFile_bin (string): binary file name
* vcFile_prb (string): probe file name (.prb extension)
* vcFile_prm (string): parameter file name (.prm extension)
* fAsk (logical, 1 by default): If 1, ask user if the file exists. Otherwise, overwrite the .prm file.
* vcFile_template (string, optional): template file name. 

## Output
* vcFile_prm: parameter file name (string)
* vcPrompt: error prompt (empty if no errror is found)