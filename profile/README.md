# WAIPIO on 5.15
## Introduction
##### This is the waipio kernel backported for the kalama base (sm8450 -> sm8550), which aims to provide a stable-as-possible experience with Linux 5.15, while 6.6 is being ported.

### Status
#### UNTESTED
* ```kernel/xiaomi/sm8450```, Fully backported and buildable, cnss2 driver is missing
* ```kernel/xiaomi/sm8450-devicetrees```, Buildable
* ```kernel/xiaomi/sm8450-modules```, audio-kernel is backported.

### Backports
* This project depends on kalama, as it provided a *not-so-bad* support for waipio initially, so importing/cherry-picking cupid-developments work on the kalama base and then backporting them is a option, and thats what i did

### Supported devices
* ```Xiaomi 12``` (*codenamed: cupid*)
* ```Xiaomi 12 Pro``` (*codenamed: zeus*)
* ```Redmi K50 Gaming / POCO F4 GT``` (*codenamed: ingres*)

### IMPORTANT
* if you've come across a commit which has authorship issues, report it like the second you find it, i will fix it as soon as i open my laptop, although all of the backports are done by me, i have to respect the people who did the same thing before me.

### Credits
* Backporting -> @ParsaAslaniYC / https://t.me/itzParsaYC (me)
* Base kernel -> cupid-developments
* Base trees (qcom_sm8550/-devicetrees/-modules) -> LineageOS 
