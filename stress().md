## Overview
Makes intensive processes at large scales.
## Usage
Import with:  
> from time_functions import stress

Declared as:
> stress(rep: int, showBar: bool)

### Variables
- `rep`: how many times to repeat(Best results if this is 1000000+).
- `showBar`: to show a progress bar or not.
### Purpose
To fake processes or to make loading natural.
***
> [!TIP]
> Make `showBar` true to get a beautiful progress bar  
> from `alive-progess`.  

> [!CAUTION]
> Running stress() on low-end computers for a long time can be damaging!  
> On low-end computers it is better to use `sleep` from `time.sleep` 
> in some cases.  