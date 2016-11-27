#Welcome to the CashMashine-JS-Emulator wiki!

##General OverView
Project goal is to build Cash Machine(ATM) Emulation using JavaScript for studying purposes.
Application should have good-looking user interface and emulate behavior of real cash machine.

## User Interface
Interface should have similar look to real world ATM.
#### Simple Scratch
![Simple Scratch](http://image.prntscr.com/image/9941a4b878454a66bf1582431a15f594.png)

###Additionally Interface should have ability:
#### Choose card from card holder
##### MockUp
![Card Holder MockUp](http://image.prntscr.com/image/e07fa524d48a40448dc309d00ad640b7.png)

#### Upload money into ATM
_TODO: Provide Mockup_

##User Flow
#### Card insertion
Card insertion process should be done using drag-and-drop from card holder(where user can select card from list) to card reader in AMT.

#### Card Flow in the following:  
![Pin Flow](https://camo.githubusercontent.com/7dc7a7c82910bfa900c62cb57ca29712a9431a95/687474703a2f2f6461746173796d70686f6e792e636f6d2e61752f77702d636f6e74656e742f75706c6f6164732f323031332f30342f61746d5f6578616d706c652e706e67)

#### Ability to check balance
Precondition: User should be authorized.
User should have ability to check balance, by selecting option in menu.
As a result card balance should be displayed in the middle of ATM screen and return button.

#### Ability to cash out money
Precondition: User should be authorized.
User should have ability to cash out, by selecting option in menu.
Should be shown screen with next options:
- Small notes
- Big notes
- _List of predefined options(100, 500, 1000..)_
- Custom Amount
- Cancel

#### Ability to load cash into ATM
_TODO: Provide more details_

##[Components Architecture](https://github.com/Varkh/CashMashine-JS-Emulator/wiki/Architecture)

