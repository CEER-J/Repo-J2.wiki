# 3.1 Functions from user and design perspective:
| Sl | functions from user perspective | functions from designer perspective |
| -- | ------ | ---------- |
| 1 | The machine should be able to mix upto 4 spices	| Yes the machine will be able to mix 4 spices 
| 2 | The machine should not make a lot of noise	| Yes the machine has silent operation
| 3 | The machine should be budget friendly	| Yes the machine has a budget of 3500rs
| 4 | The machine should have packaging option	| Yes the masala is packed and brought to you
| 5 |  The battery should last upto 15 hours	| The machine battery will last upto 8 hours 
| 6 |    It should be able to mix the spices properly | It will mix the spices in definite proportion 
| 7 | It should mix wet and dry spices | It will mix only dry spices
| 8 | It should indicate when the mixing is completed | It will indicate you when the mixing is completed 
| 9 | It should be  fully automatic | 	Only the mixing is fully automatic the packaging is manual 
| 10 |  Should be user friendly | Yes it can be operated by any age people 


# 3.2 Function tree:
![Screenshot (11)](https://user-images.githubusercontent.com/120299609/209835551-dc10f8b3-8e1c-46e4-b08c-7ae82b66e87a.png)



# 3.3 Function clustering:
![Screenshot (13)](https://user-images.githubusercontent.com/120299609/209951686-9db62e8f-2bef-4267-a1ae-41168651390d.png)



# 3.4 Subsystems Identified:
|SL| 	  Subsystem
|--| ----|
|1|    Holding unit
|2|    Indication unit
|3|    Mixing unit
|4|    Packaging unit





# 3.5 Interaction details
 |Holding Unit|Indication Unit|Mixing Unit|Packaging Unit|
 |-----------|-----------|-----------|-----------|
 |Spatial|No|No|Yes|
 |Data|Yes| No| No|
 |Material| No|Yes|No|

|Indication Unit|Holding Unit|Mixing Unit|Packaging Unit|
|---------|-------|------|---------|
|Spatial|No|Yes|No|
|Data|No| Yes| No|
|Material|No|Yes | No|

|Mixing Unit|Holding Unit|Indication Unit|Packaging Unit|
|--------|-----|-------|--------|
|Spatial|No|Yes|Yes|
|Data|No| Yes|No|
|Material| No|No| Yes|

|Packaging Unit|Holding Unit|Indication Unit|Mixing Unit|
|-----|------|------|-----|
|Spatial|No|No|Yes|
|Data|No|No|Yes|
|Material|No|No|Yes|






# 3.6 Morphological chart:
|Serial no.| Subfunction| Mean 1| Mean 2| Mean3| Mean 4|
|-------|-------|-------|-------|-------|-------|
|1|Power Supply|![image](https://user-images.githubusercontent.com/120299609/210102378-cde1a3b9-6e7d-47d7-97e2-75be58e42186.png) <br> Dc power supply | ![image](https://user-images.githubusercontent.com/120299609/210102445-669f90a7-da3e-43ff-9ed8-78112fd07d30.png) <br> Ac power supply| ![image](https://user-images.githubusercontent.com/120299609/210102524-5857f4fc-e7c6-4c01-9a8a-f075064b6708.png) <br> Battery|![image](https://user-images.githubusercontent.com/120299609/210102553-84e6408b-b899-4c0a-b47a-e2471c498b91.png) <br> Solar|
|2|Packing| ![image](https://user-images.githubusercontent.com/120299609/210102776-f7196a95-6873-4b8d-8dd5-e8e6a3dad055.png) <br> Plastic bag|![image](https://user-images.githubusercontent.com/120299609/210102799-4bb05bf3-91b7-40f2-bec5-8692be573345.png) <br> Paper bag|![image](https://user-images.githubusercontent.com/120299609/210102816-75f20282-612f-4b0b-aa2e-91a8dc2e3959.png) <br> Cloth bag|![image](https://user-images.githubusercontent.com/120299609/210102831-3c2a2625-7c24-4c1f-9f84-7ee04e9010e2.png) <br> Box|
|3|Spice Mixing bowl|![image](https://user-images.githubusercontent.com/120299609/210102908-62575313-98a5-4aa7-b12e-89054d08aaa8.png) <br> Steel bowl|![image](https://user-images.githubusercontent.com/120299609/210141416-fd5f39d4-615b-4e64-82b4-76ad599ee305.png) <br> Cauldron |![image](https://user-images.githubusercontent.com/120299609/210102935-b4c0c4f7-a562-4eaa-9cb4-41161d931a88.png) <br> Semi cylindrical bowl|![image](https://user-images.githubusercontent.com/120299609/210102950-df3e71df-7893-4142-af8e-33055b526aa1.png) <br> Plastic box|
|4|Mixing Blade|![image](https://user-images.githubusercontent.com/120299609/210102980-f2104fd7-aca1-4271-8c3a-322dcd26c0a8.png) <br> Flat blade impeller |![image](https://user-images.githubusercontent.com/120299609/210102998-91e99b3b-98e0-4840-b466-b846068c1d63.png) <br> Paddle agitator|![image](https://user-images.githubusercontent.com/120299609/210103025-89f84fd1-a8c3-4ab1-94ad-7f0a045fc938.png) <br> Regular mixer blade|![image](https://user-images.githubusercontent.com/120299609/210103038-6d7a7ba5-ae84-4bfb-81c6-af6bd9b16521.png) <br> Spiral blade|
|5|Indicator|![image](https://user-images.githubusercontent.com/120299609/210103094-14a6f0c4-4e3a-4543-b29e-b1b812fc2088.png) <br> Buzzer|![image](https://user-images.githubusercontent.com/120299609/210103108-7d5429f1-e8d3-4991-a031-6b9a962372d2.png) <br> Speaker|![image](https://user-images.githubusercontent.com/120299609/210103122-37d5867a-fb32-4a61-ac8b-a74d1c7fbf2d.png)<br> Screen|![image](https://user-images.githubusercontent.com/120299609/210103138-f386138e-17d3-4c91-bc95-1b05f1a337e7.png) <br> Led light|
|6|Motor|![](https://user-images.githubusercontent.com/105492920/171438615-37cc619a-82e2-41ca-b09b-3501158ac884.jpg) <br> Dc motor|![](https://user-images.githubusercontent.com/105492920/171438974-48e1ede3-abf6-41f8-b241-08b00619a815.jpg) <br> Ac motor|![](https://user-images.githubusercontent.com/105492920/171439412-1b77e91d-6e3b-4a6d-9151-f8a6d14084d5.jpg) <br> Stepper motor|![](https://user-images.githubusercontent.com/105492920/171440029-76fc1c9f-ce25-4f3a-8c02-ba65b3b1ff28.jpg) <br> Servo motor
