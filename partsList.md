# Component List
Microcontroller - [L432KC](https://uk.rs-online.com/web/p/microcontroller-development-tools/1438574?searchId=1ff30219-9f11-4fe2-9323-eb3be10020a7)
- Cheaper than G031K8 with more flash and RAM memory.

DCDC Converter - [JCB0324S09](https://uk.farnell.com/xp-power/jcb0324s09/dc-dc-converter-3w-one-9v-o-p/dp/1859117)
- Requires testing.

MOSFET - [IRLZ44NPBPF](https://uk.farnell.com/infineon/irlz44npbf/mosfet-n-ch-55v-47a-to-220ab/dp/8651418) or can use the STP16NF06L supplied in Rankine. 
- Both are overkill, however, IRL is slightly more suitable as less resistance (mW range conduction loss difference but could be good to test both for report).

LCD - [DFR0555](https://uk.farnell.com/dfrobot/dfr0555/lcd-display-module-kit-i2c-blue/dp/4733237)
- No reason to pick one over the other as long as it supports I2C and is cheap.

Diode - Fine to use supplied diode in lab. 
- The flyback diode is used to protect the other components form the inductive load but there are some other configurations we can test. For safety we could ideally want the solenoid to depower instantly, however the time taken to do this is set by how fast the current can decay which is set by the forward voltage drop of the diode. 
  - We could test effects of adding in a Zener diode. 
  
Watchdog Timer - [SOT-23](https://uk.rs-online.com/web/p/watchdog-timers/6867506?cm_mmc=UK-PLA-DS3A-_-google-_-CSS_UK_EN_PMAX_DLG-_--_-6867506&matchtype=&&gclsrc=aw.ds&gad_source=1&gad_campaignid=23801851129&gbraid=0AAAAADkeWNP7B4vFmm_6gYV0lS9NU3sHE&gclid=CjwKCAjw48TUBhBREiwAK0GnQZ_KSy_F0AKFQfKR1UvuY5o8Kgi3nt-TfbLTFNFK04AJoi4pEKv_uRoCK10QAvD_BwE)
- Not sure how we could test this as it's a surface mount component, and so would be a lot better to get preinstalled on the PCB.

[Emergency Stop](https://uk.rs-online.com/web/p/emergency-stop-push-buttons/1682546?cm_mmc=UK-PLA-DS3A-_-google-_-CSS_UK_EN_PMAX_DLG-_--_-1682546&matchtype=&&gclsrc=aw.ds&gad_source=1&gad_campaignid=23801851129&gbraid=0AAAAADkeWNP7B4vFmm_6gYV0lS9NU3sHE&gclid=CjwKCAjw48TUBhBREiwAK0GnQTz8KRQjLhXyeUrB_xURHmZpAOkNMB5tb-TMWf_06aVgWfQprm8ggRoCYcUQAvD_BwE)
- Believe this one would work, also has a lock. 
- 2NC is better for 1NC for redundancy. 

[Wall Adapter](https://uk.rs-online.com/web/p/ac-dc-adapters/2012631)
- Possibly cheaper on other sites but need to check safety.
- 2.1A maybe be overkill but would like to have testes solenoid and DCDC converter ideally first to be sure on requirements. 

[DC Barrel Jack](https://uk.farnell.com/switchcraft-conxall/pcl721au/dc-power-jack-2-1mm-5a-24v-tht/dp/4758696?)
- May be able to source in Rankine. 

Solenoid - [SD0837](https://uk.rs-online.com/web/p/linear-solenoids/9059944) 
