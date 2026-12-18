![The Callable Sorting Garbage Bin: A Robot That Brings Recycling to You](images/banner.png)

# The Callable Sorting Garbage Bin

**A working robot that comes to you and turns the right recycling compartment towards you.**

Recycling often fails at the moment someone chooses the wrong bin. Our robot helps at that moment. It is designed for shared seated spaces such as a Majlis, a university lounge or a waiting room, and for people who cannot easily walk to a bin.

[How it works](#how-it-works) · [Results](#results) · [Design](#design) · [Expected impact](#expected-impact) · [Team](#team)

## How it works

![Five steps: call, arrive, identify, sort, return](images/how-it-works.png)

There is no app to install. The three compartments are **Recyclable**, **Paper** and **General Waste**.

| Leaving to answer a call | Returning to its station |
|:---:|:---:|
| ![The robot driving away from its station](images/robot-leaving-station.gif) | ![The robot arriving back at its station](images/robot-docking.gif) |

## Results

We tested the complete cycle in two real rooms: a home Majlis and a university Majlis.

| Test | Result |
|---|---|
| Seats reached | **10 of 11** (one home seat was blocked by furniture) |
| Docking at its station | **5 of 5** trials, with a final error of up to 18 mm |
| Turning the correct compartment to the user | Worked for all three compartments |
| AI classification | **98.14%** on 1,612 test images* |
| Moving to a new room | Set up in a few hours, with no change to the core functions |

<sub>* Best case. The training photos were balanced with altered copies before they were divided into training and test sets, so some test images may resemble training images. We plan to verify this result on new photos.</sub>

![The robot at its station in the university Majlis](images/university-majlis.jpg)

## Design

![Front and top views of the robot with dimensions](images/design-drawing.png)

| Part | What it does |
|---|---|
| Kobuki mobile base | Moves the robot and turns the bin |
| RPLiDAR A1 | Maps the room, finds the robot's position and detects obstacles |
| Upper camera | Sees the item so the AI can classify it |
| Lower camera | Finds the AprilTag marker used for docking |
| Raspberry Pi 4 | Runs the AI model on the robot |
| Three ultrasonic sensors | Measure how full each compartment is |
| Laptop | Plans the route and hosts the calling page over Wi-Fi |

The compartments are fixed 120° apart and the whole robot turns to present the right one, so the bin needs no extra motor.

**Estimated hardware cost:** about AED 6,950, excluding the laptop. This combines our purchases with online prices for the parts we did not buy.

## Expected impact

We estimate that one robot in a university lounge could correctly separate about **88 kg more recyclables a year** and avoid about **258 kg of CO₂e**.

**This is an estimate, not a measurement.** A four-week pilot would let us measure it.

<details>
<summary>How we calculated it</summary>

1. Waste handled: 60 items a day × 20 g × 200 days = 240 kg a year
2. Paper and recyclables: 60% of 240 kg = 144 kg
3. Sorted correctly with the robot: 80% of 144 kg = about 115 kg
4. Sorted correctly with open bins: 19% of 144 kg = about 27 kg
5. Difference: about 88 kg a year
6. Emissions: 88 kg × 2.94 kg CO₂e per kg = about 258 kg CO₂e

The 19% comes from a [2026 university waste study](https://www.mdpi.com/2071-1050/18/22/11582). The emissions factor is based on US EPA data (WARM, version 16) for recycling compared with landfill, using an assumed mix of materials. The other inputs are our assumptions. The robot's own electricity use is not deducted.

</details>

## What comes next

- Test the AI on new photos of local waste
- Run a four-week pilot and weigh the sorted waste
- Add a charging dock, since charging is manual today
- Move route planning from the laptop to a computer on the robot

## Team

**Hala Samer Chikh Aljabal · Yasmin Magdy Loksha · Shahd R. W. Ghazal · Hamad Abdulla Alnuaimi**

The robot was developed as a Computer Engineering capstone at Abu Dhabi University with Abdulla Manea Al Ahbabi, supervised by Prof. Mohammed Ghazal. It won **3rd place at the 13th Undergraduate Research & Innovation Competition (URIC 2026)**.
