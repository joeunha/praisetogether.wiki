## Problem
**`grunt test` 명령어 입력시 아래와 같은 메시지가 출력되는 경우**

`jit-grunt: Plugin for the "karma" task not found.`
`If you have installed the plugin already, please setting the static mapping.`
`See https://github.com/shootaroo/jit-grunt#static-mappings`

`Warning: Task "karma" failed. Use --force to continue.`


## Solution
**아래의 명령어를 실행하여 필요한 도구를 설치하여 해결**

`npm install grunt-karma karma karma-phantomjs-launcher karma-jasmine jasmine-core phantomjs-prebuilt --save-dev`