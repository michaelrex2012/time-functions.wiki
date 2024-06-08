# convertTime
## Overview
This basic method can convert time.
## Usage Steps
1. Firstly import this method:  
`from convert-time-bacic import convertTime`
2. Then call the function:  
`convertTime()`
3. Inside the function type required variables:  
`convertTime(time, inputType, outputType)`
4. Done! The function is ready to run.
## Inputs
time: `int`, time in units of inputType.
inputType: `string`, unit of time used in the `time` variable. Can be "minutes" or "hours".
outputType: `string`, unit of time that is desired in the output. Can be "minutes" or "hours".
## Outputs
In this case the function will look like this:  
`convertTime(3, "hours", "minutes")`
The output will be 3 * 60 or `180`.
Switch the "hours" and "minutes" and the output is 3 / 60 or `0.05`.
If both the inputType and outputType are the same the output will be `3`.
If either inputType and outputType aren't "hours" or "minutes", then the output will be `inputType must be 'minutes' or 'hours'` or `outputType must be 'minutes' or 'hours'` depending of the invalid variable.
***
Thanks for reading, hope you enjoy this feature!