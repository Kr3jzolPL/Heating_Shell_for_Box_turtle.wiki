This section will explain to you how macros works

- If you want to use "Drying function" same as dryer, there is macro named "HEAT SOAK"
- For example, we want 80C temp in heater, dry for 6H and start timer at 40C you need to press small arrow pointing down near "HEAT SOAK" macro and insert these values

<img width="329" height="360" alt="Screenshot_5" src="https://github.com/user-attachments/assets/c3086a66-4e23-4d0c-9c3c-67b54fae43f2" />

- When you will press send, the heater will heat to desired temp here will be 80C, the temp in chamber will rise to 40C then timer will start, after 6H of drying the heaters turns off
- All status are printed in console, timer temp etc, Also you should see messages in top left corner about status " 


- The heating function can be turn off at any time using "Cancel Heat Soak" Macro

- If you want to keep humidity below certain %, there is "Humidity Soak Auto" Macro
- For example we want to keep chamber below 20%, you will need to press small arrow pointing down near "Humidity Soak Auto" Macro and insert these values 
<img width="287" height="256" alt="Screenshot_6" src="https://github.com/user-attachments/assets/3e98b274-ad11-466f-bd47-875f7d4142d7" />

- The heating cycle will start, heater in that config is setup to be working at 80C, The heater will start if humidity is bigger than 20% then shuts off when humidity will drop below 20%, there is no timer which means the heater will turn on then off according to the humidity in chamber

- The heating function can be turn off at any time using "Cancel Humidity Soak Auto" Macro

- The "Dry ABS, Dry PLA" are templates for heater temp, they are still in WIP