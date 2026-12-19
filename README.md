![SortReachAI: Bringing the Circular Economy Within Everyone's Reach](images/banner.png)

# SortReachAI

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
| Returning to its HOME position | **5 of 5** trials, within the ±20–30 mm tolerances |
| Turning the correct compartment to the user | Worked for all three compartments |
| AI classification | **98.14%** on 1,612 test images; **98.32%** for paper and recyclables* |
| Moving to a new room | Set up in a few hours, with no change to the core functions |

<sub>* Best case. The training photos were balanced with altered copies before they were divided into training and test sets, so some test images may resemble training images. We still need to verify these results on new, independent photos.</sub>

![The robot at its station in the university Majlis](images/university-majlis.jpg)

## Design

![Front and top views of the robot with dimensions](images/design-drawing.png)

| Part | What it does |
|---|---|
| Kobuki mobile base | Moves the robot and turns the bin |
| RPLiDAR A1 | Maps the room, finds the robot's position and detects obstacles |
| Upper camera | Sees the item so the AI can classify it |
| Lower camera | Finds the AprilTag marker at the HOME position |
| Raspberry Pi 4 | Runs the AI model on the robot |
| Three ultrasonic sensors | Measure how full each compartment is |
| Laptop | Plans the route and hosts the calling page over Wi-Fi |

The compartments are fixed 120° apart and the whole robot turns to present the right one, so the bin needs no extra motor.

**Estimated hardware cost:** about AED 6,950, excluding the laptop. This combines our purchases with online prices for the parts we did not buy.

## Expected impact

We estimate that one robot in a university lounge could correctly separate about **115.2 kg of paper and recyclables a year**.

**This is a projection, not a measurement.** It is also not the extra amount gained compared with ordinary bins. A four-week pilot would show the real benefit.

<details>
<summary>How we calculated it</summary>

60 items a day × 20 g × 200 days × 60% paper and recyclables × 80% correctly separated = 115.2 kg a year

| | Low | Base | High |
|---|---:|---:|---:|
| Items per day | 30 | 60 | 120 |
| Average item weight | 15 g | 20 g | 25 g |
| Share that is paper or recyclable | 50% | 60% | 70% |
| Assumed correct separation | 60% | 80% | 90% |
| **Correctly separated per year** | **27 kg** | **115.2 kg** | **378 kg** |

All inputs are planning assumptions. We do not estimate CO₂ savings until we have measured local waste and the robot's energy use.

</details>

### UN Sustainable Development Goals

- **SDG 12, Responsible Consumption and Production** (main goal): separating waste at the source
- **SDG 11, Sustainable Cities and Communities:** accessible waste collection in shared indoor spaces
- **SDG 9, Industry, Innovation and Infrastructure:** robotics and on-board AI for sustainable services

## What comes next

- Test the AI on new photos of local waste
- Run a four-week pilot and weigh the sorted waste
- Add a charging dock, since charging is manual today
- Move route planning from the laptop to a computer on the robot

## Team

**Hala Samer Chikh Aljabal · Yasmin Magdy Loksha · Shahd R. W. Ghazal · Hamad Abdulla Alnuaimi**

The robot was developed as the Computer Engineering capstone “The Callable Sorting Garbage Bin” at Abu Dhabi University with Abdulla Manea Al Ahbabi, supervised by Prof. Mohammed Ghazal. It won **3rd place at the 13th Undergraduate Research & Innovation Competition (URIC 2026)**.
