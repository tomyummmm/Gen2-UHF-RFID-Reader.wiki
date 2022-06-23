This is a follow up for the PiSDR distro we discussed that day when returning equipment to the lab, I forgot about this. Can just forward this email to the people taking over our project.

The people taking over our project will have 2 choices, the 1st is to port over the entire project from 3.8 to GNU Radio 3.9 OOT Module in order to use the newest version 6.1 with 64-bit support of PiSDR. Possible performance increase over 32-bit version.

[luigifcruz/pisdr-image: 🥧 A SDR Linux Distro for the Raspberry Pi and other SBC. Compatible out of the box with multiple SDR. - GitHub](https://github.com/luigifcruz/pisdr-image)

[GNU Radio 3.9 OOT Module Porting Guide](https://wiki.gnuradio.org/index.php/GNU_Radio_3.9_OOT_Module_Porting_Guide)


The 2nd choice is to use the older version of PiSDR 5.0 which uses GNU Radio 3.8, and the respective packages which work specifically with 3.8. But they will need to look through all and double check.
	
[Release PiSDR Version 5.0 · luigifcruz/pisdr-image](https://github.com/luigifcruz/pisdr-image/releases/tag/v5.0.0)

All packages listed here
	
[pisdr-image/builder/stage4 at v5.0.0 · luigifcruz/pisdr-image](https://github.com/luigifcruz/pisdr-image/tree/v5.0.0/builder/stage4)

So for example, look at the package and the bash script to ensure correct version. Like the 3rd image for gr-limesdr where bash script git checkout the GNU Radio 3.8 compatible version.

![image](https://user-images.githubusercontent.com/65211592/175290075-ef7ddafc-ed53-4f41-aad3-9e160003f7b6.png)

![image](https://user-images.githubusercontent.com/65211592/175290097-c1b66964-3bc9-4ba1-a519-a235c19689b8.png)

![image](https://user-images.githubusercontent.com/65211592/175290107-542cca3d-867e-422a-b28b-852a681d42fd.png)


Best regards,
Mervin Ling Tong Yang