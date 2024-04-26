Reference - https://www.youtube.com/watch?v=-GR52czEd-0

### Relative vs absolute units
Absolute unit is measured in pixels (px) - pixel will remain the same no matter where it is displayed

Relative unit is measured in percentage (%) - percentage is based of it's parents size

![image](https://github.com/florypaul/Questions/assets/101526610/76a9a3e3-f639-452f-a13c-148a5202bd05)


### Viewport units - 

View Width and View Height - vw and vh are relative to screen size
1vw = 1% width of the entire screen size, so 100vw will take up entire width and 50 vw will take half the width of the screen

1vh = 1% height of the entire screen height, so 100vh will take up 100% entire screen height and 50 vh will take 50% half of the screen height

![image](https://github.com/florypaul/Questions/assets/101526610/9e9a35fa-5a32-4500-98a5-b95ac993b9c8)


### Rem vs em

Rem and em are relative to the font-size defined

Rem is relative to the root  font size 
em is relative to it's parent font size - 1em = 100% of it's parent font size e.g parent { font-size: 30px} then child will be 100% of parent size
Rem  will always be same no matter where you give it on the page) but em will be different based on parent

![image](https://github.com/florypaul/Questions/assets/101526610/3a0b08f9-7961-497d-ba40-29739bd8297d)


**em** can be used for scenarios where you want the other items like icon with it also to increase, in the picture below the redbox icon also increased 
![image](https://github.com/florypaul/Questions/assets/101526610/d0e09319-256a-454c-927b-311bf64b6904)


### How percentage units scale

Percentage is also like em relative to it's parent's font size

### FR unit - works only with Flex box containers
