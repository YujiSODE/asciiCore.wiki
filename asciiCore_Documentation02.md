# asciiCore/asciiCore_preview.js
Simple particle simulation in ascii art.  
GitHub: https://github.com/YujiSODE/asciiCore  
Wiki: https://github.com/YujiSODE/asciiCore/wiki  
>Copyright (c) 2018 Yuji SODE \<yuji.sode@gmail.com\>  
>This software is released under the MIT License.  
>See LICENSE or http://opensource.org/licenses/mit-license.php
______
## Script to show simulated result in HTML.
## 1. Synopsis
`asciiCore_preview(asciiArt?,delay?);`

## 2-1. Description
This function shows an array of ascii art in `<pre>` HTML element that has id of `"asciiCore"`,  
and it returns `intervalID` for `clearInterval(intervalID)`.

### 2-2. Parameters
- `asciiArt`: an array of ascii art
- `delay`: an optional delay in milliseconds with default value of 250
