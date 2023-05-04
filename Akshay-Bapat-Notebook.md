****Akshay Bapat Notebook****
**Table of Contents**
1. Week 1(2/6-2/13)Design Proposal due 2/9
2. Week 2(2/14-2/21)
3. Week 3(2/21-2/28)Design document due 2/23 Team Contract 2/24
4. Week 4(3/1-3/10) First Round Order PCB/Teamwork Evaluation
5. Spring Break
6. Week 5(3/20-3/26)Second Round Order
7. Week 6(3/27-4/2) Third Round Order
8. Week 7(4/3-4/9) Fourth Round Order
9. Week 8(4/10-4/16)Fifth Round Order
10. Week 9(4/17-4/23) Mock Demo
11. Week 10(4/24-4/30) Final Demo
12. Week 11(5/2) Final Presentation

**2/06/2023**
- Group met to work on the 445 team proposal for our footballytics project. We went over design requirements and revised our block diagram while creating detailed weekly checkpoints and goals we wish to achieve. 
- We were able to complete a rough draft proposal including Problem and Solution Statements, Block Diagram, Design subsystem overviews, and an Ethics/Safety portion.

- Akshay Bapat

**2/07/2023**
- Will be meeting with the TA to go over roughdraft for the proposal-deadline for the proposal is Thursday Feb 9th.
Main issues we saw with our project
-creating the enclosure. remember to have pictures when you work on the project and include in the notes"
as detailed as you can.
- Akshay Bapat

**2/13/2023**
* Created most of the schematic for the pcb. Will include the Li-Ion Charging capabilities. BNO055 is a 9 axis module that has already been created making makerfab. But I took initiative in finding the schematic for the design and replicating it onto Kicad. I only have an issue now with the esp32 moudle. This module will work on relaying GPS information and our data via bluetooth. I have yet to find the schematic online. I have also begun compiling a parts list that we will need for the project. 
-Akshay Bapat

<img width="845" alt="Screen Shot 2023-02-16 at 12 51 11 PM" src="https://user-images.githubusercontent.com/54824917/219460876-44369d33-3b76-463f-9abe-2f063e87df02.png">

**2/16/2023**
-Had team meeting and delegated work to teammates. The following is what we wish to complete for our meeting on Saturday and beyond.

**Goals**:Next meeting 2pm saturday grainger 4th floor

ESP 32 module build kiCad schematic- vibhav
What li-ion battery is required? Build circuit on kiCad and find out how to test 
-Complete tolerance analysis and build chart -detailed documentation on how it connects to the other modules on our pcb -varun
-complete by Sat?
Someone proof-read the schematic 
Sunday start work on documentation and complete by tuesday sent to TA for verification 
-Akshay 

**2/18/2023**

- began work on design document.
- We divided up all of our work and discussed Vibhav would work on the Esp32 module and Varun on the Lithium Ion Charging module. I would be charged with revising all the subsystems/intro/ schedule/ labor costs/ and parts list. I created the following image as visual aid. 
-Akshay Bapat

<img width="515" alt="Screen Shot 2023-02-21 at 4 30 31 PM" src="https://user-images.githubusercontent.com/54824917/220473466-cf96f317-e140-4e83-8486-ac133b6d2f39.png">
- Akshay Bapat

**2/21/2023**

- We went over design document and want to improve the requirement and verification parts in our proposal. We have the following ESP32 with DWM1000 module included in our circuit. 

<img width="423" alt="Screen Shot 2023-02-21 at 4 35 57 PM" src="https://user-images.githubusercontent.com/54824917/220475338-6cdd9868-d9ed-4ffe-9aa9-cbff60256a47.png">

**Goal:** After meeting with our TA we will also go over our part list and KICAD schematic that we can send out today.
- Akshay Bapat

Spring break and Started work on PCB order and figures
**3/8/2023**
- We have not yet ordered the required resistors and minor parts for our PCB. I have spent most of spring break efforts in designing the PCB. Below we can see a version of what it may look like after it has been completely built.

<img width="502" alt="Screen Shot 2023-05-04 at 3 00 59 PM" src="https://user-images.githubusercontent.com/54824917/236316347-93810ade-07a6-44b0-9a1f-e3ba6f5f7c18.png">
- Akshay Bapat

**3/14/2023**
- We were working on the algorithm for tag
Start-> initialize module as a tag-> listen for anchor coordinates-? calculate distances-> perform trilateration for identifying toy position.

<img width="272" alt="Screen Shot 2023-05-04 at 2 57 14 PM" src="https://user-images.githubusercontent.com/54824917/236315646-704d5e0e-d620-41df-b052-879436ca41d4.png">

<img width="294" alt="Screen Shot 2023-05-04 at 2 57 02 PM" src="https://user-images.githubusercontent.com/54824917/236315611-f4824e14-df75-4193-b2fc-8a7611f82acb.png">

- This flow chart will be a good guide on how to program the tag
- Akshay

**3/19/2023**
-  our current objective is to get the program ready and being able to ensure when we start testing as soon as we get all of our parts. We download the Arduino IDE and start getting all the requirements required for testing our PCB when it arrives. When testing our PCB we will use the MakerFab documentation regarding the ESP32 and DW1000 breakoutboards.
- Akshay Bapat

**3/20/2023**
- We were now under pressure to submit our PCB order. Although it had passed audit submission before we were unable to get in our order before Spring Break and the first order deadline. TA Zhang was busy on the 22nd date and as such we sent our PCB order to Vishal Dayalan to complete our order request. Because we had sent him the email in person he was able to acknowledge that he had received our email for the PCB order. Now we wait to get our PCB.
<img width="638" alt="Screen Shot 2023-05-02 at 12 01 05 AM" src="https://user-images.githubusercontent.com/54824917/235582953-b7a82c3a-7445-4701-9a18-ee2ec49463a8.png">
- Akshay Bapat

**3/23/2023**
- We were informed that all our parts had been delivered and as a result we could start working on breadboarding. 
- Upon looking at the parts we were sent we found out that all parts have castellated vias which mean the section in which we have to solder are on the bottom of the ESP32 and the DWM1000. This means we would need to use soldering paste and a stencil in order to put the parts onto the board

- Akshay Bapat

**3/27/2023**
- We had our weekly meeting with our TA and he had mentioned that today was the review session. We told him we had already sent out our PCB order to Vishal Dayalan and we should be receiving our new PCB order in a couple weeks. 
- Attending the review session we found out that we did not need to build a stencil, this came pre-made with our PCB when we send out the order.
- Akshay Bapat

**3/29/2023**
- Individual progress reports were due today. This did not take that long to complete as we had kept track of all of the work we had done over the month and we were making steady progress on our research for IMU data collection and Arduino Code.
- Akshay Bapat

**4/3/2023**
- We had done a significant amount of research to track IMU data.
https://learn.sparkfun.com/tutorials/graph-sensor-data-with-python-and-matplotlib/update-a-graph-in-real-time#
<img width="381" alt="Screen Shot 2023-05-02 at 6 42 59 PM" src="https://user-images.githubusercontent.com/54824917/235808107-3b9bd77d-9088-4e22-a465-876812bc717f.png">
- Akshay Bapat

Sample code of being able to take IMU data and print it into plots.
**4/4/2023**
- We found out that our order sent to Vishal Dayalan was never actually sent out as he "forgot" and we had to contact Jason Paximadas as a result. Communication with Jason allowed us to understand that their were several issues with our PCB that needed to be addressed.
- Akshay Bapat

**4/5/2023**
- Continued research on the IMU data collection aspects and taking tracking data and printing it onto the serial monitor.
- Continued conversation with Jason between 4/4-4/5 we were able to complete a rough PCB order that would be sent out in the 4.5th order.
<img width="564" alt="Screen Shot 2023-05-02 at 6 49 56 PM" src="https://user-images.githubusercontent.com/54824917/235808821-3cd07276-fbb2-47a6-bcca-5545c39cf204.png">
- Akshay Bapat

**4/7/2023**
- It is now 2 weeks until demo and we do not have anything concrete to show our TA or professors during demo and presentation. We take the initiative to buy dev kits which will have the IMU sensor suite and the ESP32 already pre-soldered onto PCBs. Using this we will not have to worry about soldering any of our parts. We will just have to ensure all parts have power and the right wires are connected to the right ports. We buy parts off of this [website](https://www.espressif.com/en/products/devkits). We had spent an extra 20$ on shipping so it would come in a week instead of 2. 
- Akshay Bapat

**4/9/2023**
- We had done more research on IMU and ESP32 programming. Below we can find an example of code we will be modifying to meet our own needs in the project. We will not utilize the pen features but will be writing the output to a secondary screen where we will be able to visualize the ball position on a football field. 

<img width="388" alt="Screen Shot 2023-05-04 at 3 02 36 PM" src="https://user-images.githubusercontent.com/54824917/236316677-bd7d2c3a-5b3b-496c-ad75-56c327679fac.png">

- Akshay Bapat

**4/21/2023**
- Last round of PCB orders have arrived. We started looking at PCB oven usage and using the solder paste to attach the components but we are more occupied with working on the programming for the IMU and the ESP32. 
- Using some sample data from the IMU i was able to create different graphs which would help us better understand the sensor data being outputted in serial 
![image](https://user-images.githubusercontent.com/54824917/235584512-e5760f0a-7bac-459f-82b4-d630410c8474.png)
![image](https://user-images.githubusercontent.com/54824917/235584530-880b6485-eae6-4eb7-a0de-12b529a0cfc0.png)
![image](https://user-images.githubusercontent.com/54824917/235584550-1b7ac355-b002-4d66-a089-c842ef51ac84.png)

- Akshay Bapat


**4/23/2023**
- We spent a significant amount of time today trying to make sure our adelay factors were accurate in respect to each tag. In the images below you can see us tracking the distance between tag and anchor, checking the readings and then using a physical tape major to check how accurate each tag was. We would track this data across multiple adelay factors to see which one was the most accurate.

<img width="514" alt="Screen Shot 2023-05-01 at 11 37 38 PM" src="https://user-images.githubusercontent.com/54824917/235580493-4ab1390d-b5c8-47d7-b75c-967b6dcbc76a.png">
<img width="505" alt="Screen Shot 2023-05-01 at 11 38 35 PM" src="https://user-images.githubusercontent.com/54824917/235580463-6ecb07d8-2eb0-47ba-85a7-80ce5cf97fc0.png">
<img width="510" alt="Screen Shot 2023-05-01 at 11 38 17 PM" src="https://user-images.githubusercontent.com/54824917/235580481-fc53c709-5736-412f-b133-12ea8be05732.png">
<img width="461" alt="Screen Shot 2023-05-01 at 11 38 01 PM" src="https://user-images.githubusercontent.com/54824917/235580483-fe8100bb-78b3-47ec-9782-6b91fede0e16.png">
<img width="323" alt="Screen Shot 2023-05-01 at 11 41 22 PM" src="https://user-images.githubusercontent.com/54824917/235580764-a727ffdb-ecfa-426e-841b-46fb54c944ff.png">


- Akshay Bapat

**4/24/2023**
- We were able to complete the presentation today. We wanted to demonstrate a strong level of effort despite not having our PCB order completed due to a different TA's mistake. As a result we spent time creating enclosures for our TAGS. Our anchor piece would then triangulate its location based on the other TAG positions. 


**4/25/2023**

- We had our TA and Professor presentations today. Before the presentation we spent a lot of time revising our presentation and what points we would be going over during the presentation. I spent time working on the IMU code with Vibhav to print out the data in a real-time format. We were able to figure out a way to connect our serial data into python and print out real-time gyroscope data/tracking data on the same screen.

<img width="449" alt="Screen Shot 2023-05-01 at 11 35 51 PM" src="https://user-images.githubusercontent.com/54824917/235580119-e83992d0-b8c8-4757-b947-9f82bab94fa1.png">

- Akshay Bapat

**5/1/2023**
- We completed our [final presentation](https://docs.google.com/presentation/d/1txAQsVef2e1SB8WBxu_TSw3RQu3xX1G_/edit?usp=sharing&ouid=101048404077109730480&rtpof=true&sd=true) which we will be demoing on 5/2/2023. We met up at Grainger for 3-4 hours to discuss what points each member would say at the presentation and we went over what remaining work needed to be done before ending for the day.
- Akshay Bapat
