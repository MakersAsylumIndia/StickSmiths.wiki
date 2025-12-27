# Makers Asylum Winter Program 2025

### Project Summary

This project focuses on building a Smart Walking Stick for the Visually Impaired, designed to assist users in navigating their surroundings more safely and independently. The walking stick will be built using a PVC pipe structure and will integrate distance sensors for obstacle detection, vibration motors and a buzzer for feedback, an ESP32 microcontroller for processing and control, and a lithium-ion battery with onboard charging for portability. The goal is to create a reliable, intuitive, and affordable assistive device through iterative prototyping and hands-on learning during the Makers Asylum Winter Program.

## Day 1 – Orientation, Foundations & Initial Exploration

### December 21, 2025 | Makers Asylum, Goa

The first day of the program began with an introduction to Makers Asylum and an overview of the Winter Program structure. The session covered workshop safety, available resources, and the general expectations from participants throughout the duration of the program. This helped set the context for how projects would be approached, documented, and executed within the makerspace environment.

An ice breaker session followed, allowing participants to interact with one another and get comfortable working in a collaborative setting. This helped create an open atmosphere and encouraged communication across teams, which is essential in a shared workshop environment.

Later in the day, we spent time discussing and refining the core idea behind our project. The concept of a smart walking stick for the visually impaired was explored in detail, with early conversations around functionality, user feedback mechanisms, and overall system design. We discussed the use of distance sensors to detect obstacles, methods of communicating information to the user through vibration and sound, and the role of the ESP32 as the main controller. Considerations around power management, charging, and the physical form factor using PVC pipes were also introduced.

The day concluded with a hands-on introduction to basic hand tools, soldering equipment, and the general workflow for working in the lab. We were also introduced to GitHub as a tool for version control and documentation, with an emphasis on maintaining a daily log through the project wiki. This laid the foundation for structured documentation and reproducible work as the project progresses.


## Day 2 – Digital Fabrication, Tool Orientation & Exploration

### December 22, 2025 | Makers Asylum, Goa

The day began with a morning briefing and a daily challenge, which introduced the focus areas for the day and set expectations around learning outcomes. This session helped frame the importance of digital fabrication tools in rapid prototyping and how they would be used throughout the program.

Following this, we attended a detailed briefing on digital fabrication equipment, including 3D printers, laser cutters, and various power tools. The session covered safety protocols, machine capabilities, material considerations, and best practices for operating the equipment within the makerspace. This provided a solid theoretical understanding before moving into hands-on use.

A significant portion of the day was spent working with digital fabrication tools. We explored the workflow of 3D printing and laser cutting, gaining familiarity with machine setup, job preparation, and execution. This hands-on exposure helped us better understand the possibilities and limitations of different fabrication methods, which will inform future design decisions for our project.

The day concluded with time dedicated to updating our GitHub repository and documentation. Emphasis was placed on maintaining clear records of progress and learnings through the wiki and version control system. Alongside documentation, we also spent some time working on our team project, discussing ideas and making early progress toward the smart walking stick build.


## Day 3 – Prototyping, Electronics Integration & Design Finalization

### December 23, 2025 | Makers Asylum, Goa

The third day of the program was largely dedicated to hands-on project work, with extended time allocated for prototyping and experimentation. After a short morning briefing and daily challenge, the focus shifted almost entirely toward developing and testing the core components of the smart walking stick.

A major portion of the day was spent working on electronics integration. We connected the ESP32 to the ultrasonic distance sensors and began testing obstacle detection. While basic communication between the components was established, we encountered issues with inconsistent and inaccurate distance readings. This led to discussions around possible causes such as sensor placement, timing, noise, and code-level handling, giving us valuable insight into real-world hardware challenges.

In parallel with the electronics work, we finalized the CAD design for the physical components of the walking stick. The design process involved ensuring compatibility with the selected electronics, maintaining a compact form factor, and keeping the structure suitable for fabrication. By the end of the day, the CAD files were completed and prepared to be sent for 3D printing.

The day concluded with a brief GitHub update, documenting the progress made, challenges encountered, and current project status. Overall, Day 3 marked a significant step forward, transitioning the project from planning and exploration into active prototyping and fabrication readiness.

<img width="378" height="504" alt="day_3" src="https://github.com/user-attachments/assets/8cf0e438-1562-4ec6-80ad-1312f424434e" />


## Day 4 – Hardware Iteration, Debugging & Functional Improvements

### December 24, 2025 | Makers Asylum, Goa

The fourth day was largely dedicated to focused project work, allowing us to continue building and refining the smart walking stick through hands-on iteration. With more uninterrupted time available, the emphasis was on improving both the physical and electronic aspects of the prototype.

One of the key tasks completed during the day was 3D printing the enclosure for the electronic components. The printed box was designed to house the ESP32, sensors, and power-related components in a compact and organized manner. This helped move the project closer to a more integrated and wearable form factor.

We also revisited the ultrasonic sensor setup and addressed the detection issues encountered previously. By refining the wiring, placement, and code logic, we were able to significantly improve the accuracy and reliability of distance measurements. This step was critical in ensuring dependable obstacle detection for the user.

In addition to resolving the sensor issues, we integrated a buzzer into the system as an additional feedback mechanism. The buzzer was successfully triggered based on distance thresholds, complementing the vibration-based alerts and enhancing overall user feedback.

The day concluded with a working prototype that demonstrated improved sensing accuracy, structured component housing, and expanded feedback capabilities, marking a solid milestone in the development of the project.


## Day 5 – Assembly, Integration Challenges & Refinement

### December 25, 2025 | Makers Asylum, Goa

The fifth day continued with focused work on the project, primarily centered around assembling and refining the existing prototype. With the 3D printed enclosure ready, we began integrating the electronic components into the printed box and mounting them as intended within the design.

During assembly, we identified an issue with the 3D printed enclosure, where one face of the box had been printed inaccurately due to measurement errors in the CAD model. This affected the overall fit and alignment of the components. As a result, we decided to revisit and rework the CAD design to correct the dimensions before proceeding with a revised print.

Alongside the mechanical adjustments, we also spent time refining the electronics and software. Existing issues in the wiring and code were addressed through incremental changes, helping improve system stability and behavior. These revisions allowed for cleaner wiring, more reliable sensor readings, and better coordination between the ESP32, sensors, and feedback components.

By the end of the day, the project had benefited from both physical and logical refinements, reinforcing the importance of iterative design and testing in developing a functional and robust prototype.


## Day 6 – Pitch Preparation, User Definition & Design Iteration

### December 26, 2025 | Makers Asylum, Goa

The sixth day shifted focus slightly from hands-on prototyping to preparing for the upcoming project presentation scheduled for Day 8. We were introduced to the process of creating a clear and effective product pitch, with emphasis on communicating the core idea, identifying the target audience, and clearly defining the problem being solved.

A significant part of the day was spent discussing and refining our understanding of who the product is meant for and what specific challenges it addresses. This helped us articulate the value of the smart walking stick more clearly, especially from a user-centric perspective, and guided how we plan to present the project in a concise and compelling manner.

Alongside pitch preparation, we continued working on the physical design of the product. During testing, we identified an issue with the button used to control the system. The button was not well-maintained and required continuous pressing to keep the device turned off, which is not practical for the user. Since the system needs to fully power down with a single press, this became a usability concern.

To address this, we began exploring design solutions by working on a 3D-printed component or button holder that could better support a stable and user-friendly power control mechanism. Initial CAD exploration was started to rework this part, with the goal of improving reliability and ease of use without compromising the overall form factor.

By the end of the day, progress had been made both in shaping the project narrative for the final pitch and in identifying and addressing a key usability issue in the hardware design.


## Day 7 – Final Assembly, Integration & Physical Completion

### December 27, 2025 | Makers Asylum, Goa

The seventh day focused on completing the physical assembly of the smart walking stick and bringing all components together into a single, integrated unit. With most subsystems already tested, the primary objective was to finalize the hardware and ensure everything fit securely within the enclosure.

All electronic components were placed inside the 3D-printed box, and the full wiring was completed and organized. This included integrating the ESP32, sensors, power components, vibration motor, and buzzer into the enclosure, resulting in a clean and consolidated internal layout. At this stage, the system was fully enclosed and functionally complete.

We also printed and installed the redesigned button holder that allows the power button to remain in a stable on or off state without requiring the user to continuously press it. This resolved the usability issue identified earlier and improved overall user interaction with the device.

In addition to completing the internal assembly, we 3D printed a stand for the walking stick. The stand provides stable support when the cane is not in use and contributes to a more complete and polished physical presentation of the product.

By the end of the day, the smart walking stick was fully assembled, with all components housed in the enclosure, wiring finalized, and supporting physical parts printed and installed, marking the completion of the build phase.