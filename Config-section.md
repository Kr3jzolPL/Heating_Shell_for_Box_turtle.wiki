**Here i will show you how to add config to your setup**

- After downloading config files, you should have 2 configs files named : tch1.cfg and turtle1heater.cfg
- Add them in your Config Files Page
- In your printer.cfg file add [include turtle1heater.cfg], the tch1.cfg is included already in that config
- Edit config with your canbus_uuid
- Check Config and edit according to your setup, save if you are happy with results
- Do a pid test for 80C
- Edit config with your pid results, save your config and press firmware restart
- In Macros page, search for new macros, there should be 
<img width="684" height="505" alt="Screenshot_1" src="https://github.com/user-attachments/assets/d58a0486-f90d-4cc7-a583-1cb44eeb78ee" />
<img width="668" height="326" alt="Screenshot_2" src="https://github.com/user-attachments/assets/60e560ad-103d-47ed-bf86-3906415bfccc" />


- Add them to your groups if using "Expert" Management in general page
<img width="886" height="383" alt="Screenshot_3" src="https://github.com/user-attachments/assets/ce5a2dbb-afd2-480d-9418-95ea067f96ca" />

- After adding them you should see something like that 
<img width="548" height="197" alt="Screenshot_4" src="https://github.com/user-attachments/assets/92a1bfe6-88cf-4bbd-a828-8b66596ce780" />



**How to get more power from your heater ?**
- If you want to heat up faster, you will need to change from max_power: 0.50 to bigger number, be aware that you will need to do another pid_calibration, also i highly recommend to be near your printer if things go in bad way and don't hesitate to press emergency stop, the config is setup to throw an error and make klipper shutdown if temps exceeds 110C

verify_heater is also modified in order to prevent any shutdown if the heater have troubles to get to the temps in given time, be free to modify it or delete this config section
