Followings are hardware connection and download methods for rtl87x2g (EVB Model A), for more detail, please visit: https://docs.realmcu.com/sdk/rtl87x2g/common/en/latest/doc/quick_start/text_en/README.html#hardware-development-environment
For detailed evb guide: https://docs.realmcu.com/sdk/rtl87x2g/common/en/latest/doc/evb_guide/text_en/model_b.html 


# Download Mode Wiring
1. Before powering on the EVB, users need to ground the LOG Pin(P0_3) in either of the following ways:

   - \ **Method 1：**\ There are two dip switches on the front and back sides of the EVB. If either one switches to the 'ON' position, it indicates that the LOG Pin is grounded.
         

![test](https://docs.realmcu.com/sdk/rtl87x2g/common/en/latest/_images/GroundingLogPinMethod1.png)
         Grounding LOG Pin Method 1

   - \ **Method 2：**\ There are two dip switches on the front and back sides of the EVB. Both switches to the '1' position, users need to connect the LOG Pin to the GND cable.

      .. figure:: ../figures/GroundingLogPinMethod2.*
         :align: center
         :name: GroundingLogPinMethod2-EN
       
         Grounding LOG Pin Method 2