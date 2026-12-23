# ThunderCipher – Week 2, Day 1
## Automotive Security: Behind the Wheel

**Instructor:** Dak Pagani (as introduced in the session)  
**Track:** Week 2 – Automotive Security

## 1. Session overview

Week 2 begins the Automotive Security track. Day 1 introduces the systems behind a modern connected vehicle: electronic control units, sensors, software, communication networks, mobile applications, cloud services, and wireless interfaces.

The central lesson is that a modern vehicle is not only a mechanical machine. A weakness in a digital component may affect another component, potentially crossing from the digital world into physical vehicle functions.

The session covered:
- Vehicle evolution from mechanical systems to connected and software-defined vehicles.
- ECUs and major vehicle components.
- Mobile-app-to-vehicle communication.
- Central gateways and in-vehicle networks.
- CAN, CAN FD, LIN, Automotive Ethernet, FlexRay, and MOST.
- Attack surfaces, assets, entry points, trust boundaries, and threats.
- A simulated vehicle environment.
- Preparation for the Day 2 virtual CAN lab.

> **Safety:** These notes are for learning and authorised, controlled testing. Do not experiment on a real vehicle or another person's vehicle without explicit permission.

## 2. Why automotive cybersecurity matters

The instructor introduced a highway scenario involving unexpected braking, acceleration, steering behaviour, or other vehicle functions operating incorrectly. The security question is whether a software or communication weakness could affect a physical vehicle system.

Three broad areas were highlighted:

1. **Digital inputs:** Mobile applications, cloud services, APIs, and wireless interfaces.
2. **Vehicle networks:** Communication between electronic components inside the vehicle.
3. **Physical effects:** Vehicle functions such as door locks, windows, lights, braking assistance, and other systems.

The important concept is that a security issue in a connected component may become more serious if it crosses a trust boundary and influences another vehicle component.

## 3. Evolution of vehicles

### 3.1 Mechanical vehicles
Earlier vehicles relied mainly on mechanical systems and had fewer electronic components and software-controlled features.

### 3.2 Electronic vehicles
Vehicles gradually incorporated more electronics, sensors, and **Electronic Control Units (ECUs)**. These units monitor conditions and control particular functions.

### 3.3 Connected vehicles
Modern connected vehicles may include infotainment systems, mobile companion applications, internet connectivity, cloud-connected services, navigation, remote lock/unlock functions, and vehicle-status services.

The instructor mentioned an embedded eSIM as one way a vehicle can obtain network connectivity for online services and updates.

### 3.4 Software-Defined Vehicles (SDVs)
A **Software-Defined Vehicle (SDV)** is a vehicle in which software plays a major role in providing, managing, and updating functionality.

**Over-the-Air (OTA) updates** allow software or firmware updates to be delivered remotely. Their security is important: an attacker who interferes with an update process might try to introduce unauthorised software. Secure update systems should verify the source and integrity of updates.

## 4. Main components in a connected vehicle

### Infotainment system / IVI
**IVI** means *In-Vehicle Infotainment*. It supports media, navigation, and other applications. Examples include music playback, maps, online applications, and connectivity features. Because it may communicate with external networks and devices, it can increase the vehicle's attack surface.

### Mobile companion application
A manufacturer's app may allow an authorised owner to lock or unlock the vehicle, check vehicle status, and request supported remote services. The app typically communicates with a cloud backend rather than directly controlling every ECU.

### Navigation and GNSS
**GNSS** means *Global Navigation Satellite System*. It is the general term for satellite navigation systems used to estimate location. Location information can be sensitive personal data.

### TCU – Telematics Control Unit
The **TCU** supports communication between the vehicle and external connected services. In the simplified architecture shown in class, it links connected-service communication into the vehicle's internal communication architecture.

### Central gateway
The **central gateway** connects different in-vehicle networks and helps route communication between them. The instructor compared it to the root of a tree. It is an important trust boundary because it connects different vehicle network areas.

### OBD-II diagnostic port
**OBD-II** means *On-Board Diagnostics II*. It is a standardised vehicle diagnostic interface. Technicians can use diagnostic equipment through this port to retrieve information such as diagnostic trouble codes and vehicle data. Access should be controlled because diagnostic interfaces can expose information and supported diagnostic operations.

## 5. Electronic Control Units (ECUs)

An **Electronic Control Unit (ECU)** is an embedded electronic controller programmed to perform a particular vehicle function. It receives information, processes it according to its software, and controls or communicates with relevant components.

| ECU / system | Main role described in class |
|---|---|
| BCM – Body Control Module | Body functions such as door locks and windows |
| ECM – Engine Control Module | Engine management |
| PCM – Powertrain Control Module | Powertrain-related control; scope varies by manufacturer |
| ABS – Anti-lock Braking System | Helps prevent wheel lock during braking |
| ESC – Electronic Stability Control | Helps maintain vehicle stability |
| TCU – Telematics Control Unit | Connected services and remote communication |
| IVI – In-Vehicle Infotainment | Media, navigation, and applications |
| ADAS ECU | Driver-assistance functions and sensor information |

An ECU is not simply a performance enhancer. It is a controller responsible for defined vehicle functions. The exact ECU layout and responsibilities vary by manufacturer and model.

## 6. How a mobile application communicates with a vehicle

The instructor presented this simplified connected-vehicle workflow:

1. The driver opens the mobile companion application.
2. The driver requests an action, such as locking or unlocking the vehicle.
3. The application sends an API request to the cloud backend.
4. The cloud backend checks the request and forwards an authorised vehicle command through the connected-vehicle communication path.
5. The TCU receives the relevant communication.
6. The request reaches the central gateway.
7. The gateway routes the message to the relevant in-vehicle network and ECU.
8. The target ECU performs the requested function, if the command is valid and permitted.

For example, a door-lock request may involve the BCM. A different request would involve a different control system.

```text
Driver
  |
  v
Mobile Companion App
  |
  | API request
  v
Cloud Backend
  |
  v
Telematics Control Unit (TCU)
  |
  v
Central Gateway
  |
  +-----------------------+
  |                       |
  v                       v
CAN / CAN FD          Automotive Ethernet
  |                       |
  v                       v
Relevant ECUs         Relevant ECUs
  |
  v
Vehicle Function
```

This is a teaching-level diagram based on the session, not a universal wiring diagram. Actual architectures differ between vehicles.

### What is an API?
An **Application Programming Interface (API)** is a defined way for software systems to communicate. The mobile application uses an API to send a request to the cloud service.

- **Authentication:** Who are you?
- **Authorisation:** Are you allowed to perform this action?

Both are important for connected-vehicle security.

## 7. In-vehicle communication technologies

### CAN – Controller Area Network
**CAN** is a communication protocol commonly used by vehicle ECUs to exchange messages over an in-vehicle network. Messages use defined identifiers and data fields. It is widely used for vehicle control and status communication.

### CAN FD – CAN Flexible Data-Rate
**CAN FD** is an enhanced version of CAN. It supports a larger data payload per frame and can use a faster data phase than classical CAN.

### LIN – Local Interconnect Network
**LIN** is a lower-cost, lower-speed communication network used for relatively simple vehicle functions. The instructor gave examples such as window and wiper-related controls.

### Automotive Ethernet
Automotive Ethernet provides higher bandwidth for vehicle systems that need to move larger amounts of data. The session connected it with infotainment, ADAS, and sensor/camera data.

### FlexRay
**FlexRay** is a vehicle communication technology designed for predictable, time-controlled communication and applications with demanding timing requirements.

### MOST
**MOST** stands for *Media Oriented Systems Transport*. It was designed for multimedia communication in vehicles, such as audio and video systems.

| Technology | General use introduced in class |
|---|---|
| CAN | General communication between ECUs |
| CAN FD | CAN with increased data capacity |
| LIN | Lower-speed, lower-cost functions |
| Automotive Ethernet | Higher-bandwidth vehicle communication |
| FlexRay | Predictable, time-sensitive communication |
| MOST | Multimedia-oriented communication |

## 8. Vehicle attack surfaces

An **attack surface** is the set of interfaces, components, and paths through which a system might be exposed to security threats.

### Infotainment system
It may connect to the internet, mobile devices, applications, and internal vehicle systems. It is important to assess how it is isolated from safety-critical networks.

### Bluetooth and wireless interfaces
Wireless connectivity is convenient, but pairing, access controls, and software implementations need security assessment.

### Mobile application and cloud services
Potential concerns include account takeover, weak authentication, session hijacking, broken access control, insecure API endpoints, and improper authorisation of vehicle commands.

### Key fobs and radio-frequency communication
A **key fob** is the small remote device commonly used to lock or unlock a vehicle. The instructor mentioned approximately 433 MHz as a common frequency in some regions. Actual frequencies vary by region, vehicle, and device.

Modern keyless-entry systems may use rolling codes or other authentication mechanisms to reduce the risk of replaying previously captured signals.

### USB ports
USB ports allow external devices to connect to the vehicle. Security assessment should consider how the vehicle handles connected media and devices.

### OBD-II diagnostic interface
The OBD-II port is intended for diagnostics. It may expose vehicle information and diagnostic functionality, so physical access and diagnostic permissions should be managed appropriately.

### OTA updates and firmware
A secure update process should protect the update package, verify its authenticity and integrity, and prevent unauthorised installation or rollback where appropriate.

### Supply chain
Vehicle software and hardware come from manufacturers and suppliers. A weakness in a third-party component or development process can affect the security of the final vehicle.

## 9. Assets, entry points, trust boundaries, and threats

The session introduced a basic threat-modelling approach.

### Assets
An **asset** is something valuable that needs protection. Examples from class include vehicle commands and functions, ECUs, mobile applications, connected services, personal and location data, firmware, and vehicle status information.

### Entry points
An **entry point** is an interface through which a user, device, or system can interact with the vehicle ecosystem. Examples include the mobile app, cloud APIs, wireless interfaces, Bluetooth, USB, and the OBD-II port.

### Trust boundaries
A **trust boundary** is a point where information crosses between components or security domains that may have different levels of trust.

Examples:
- Mobile application to cloud
- Cloud backend to TCU
- TCU to central gateway
- Gateway to in-vehicle networks and ECUs

Each boundary needs suitable authentication, authorisation, validation, and monitoring.

### Threats
A **threat** is a possible action or event that could compromise an asset.

- **Spoofing:** Pretending to be a trusted user, device, or component.
- **Tampering:** Modifying data, messages, software, or configurations without authorisation.
- **Replay:** Reusing a previously captured valid message or request.
- **Account/session hijacking:** Taking control of a user's authenticated session.
- **API abuse:** Exploiting weaknesses in an API or its access controls.

### The key threat-modelling question
The instructor emphasised that it is not enough to ask whether a component can be compromised. You must also ask:

**If this component is compromised, what can an attacker do next?**

For example, a compromised mobile account could potentially expose connected-vehicle functions. An assessment should trace the possible impact through the cloud, TCU, gateway, and relevant ECUs.

## 10. Simulated vehicle demonstration

The instructor demonstrated a browser-based simulated car environment representing basic vehicle actions:

- Opening and closing doors
- Locking and unlocking the vehicle
- Starting and stopping the engine
- Selecting driving or reverse mode
- Accelerating and braking
- Using a mobile companion interface to request lock or unlock actions

The purpose was to visualise how vehicle functions and a mobile companion application might interact. This was a simulation, not a real vehicle or a demonstration of an actual vehicle exploit.

The transcript did not preserve the simulation URL in a reliable, complete form, so these notes do not invent one.

## 11. Attacker scenario and defensive thinking

A normal user sends an authorised request through the mobile application and connected backend.

A hypothetical attacker might attempt to:
1. Take over an account or authenticated session.
2. Find a weakness in an API.
3. Abuse a connected service or another exposed interface.
4. Attempt to reach vehicle functions through the connected-vehicle architecture.

The security assessment must protect the complete chain, not just the vehicle's internal ECUs.

Defensive measures that follow from the threats discussed include:
- Strong user authentication and secure account recovery.
- Secure session handling and revocation.
- Server-side authorisation for every sensitive vehicle command.
- API input validation and rate limiting.
- Secure communication between backend services and the vehicle.
- Segmentation and access controls between vehicle networks.
- Secure boot and authenticated firmware updates.
- Logging, monitoring, and incident response.

## 12. Day 2 preview: “Can you understand what your car is saying?”

The next session is expected to focus on communication inside the vehicle, particularly CAN. The instructor said participants would learn how ECUs communicate, understand CAN message formats, explore **SocketCAN**, and set up a **virtual CAN (vCAN)** network.

A virtual CAN interface allows CAN networking concepts to be explored in software without connecting to a real vehicle.

The instructor said participants would be guided through setup and that the lab package would install required tools and libraries through a setup script.

## 13. Lab and environment preparation

The instructor's guidance:
- Use Kali Linux or another suitable Linux distribution.
- A virtual machine using VirtualBox or VMware was suggested for participants who need a Linux environment.
- The planned exercises are intended to use a virtual environment; participants were told that buying automotive hardware is not required for the planned labs.
- A setup script is expected to install required tools and libraries.
- SocketCAN and virtual CAN are expected to be important for Day 2.

### Note for Android / Termux users
The instructor's setup guidance was primarily aimed at a Linux machine. Kali NetHunter running inside Termux on Android may not expose the kernel CAN networking features required by SocketCAN/vCAN. Do not assume that the lab setup script will work in a proot environment.

Before running a lab script, inspect it and its requirements. If the lab requires kernel networking features unavailable in the Android environment, use a supported Linux virtual machine or another compatible Linux host rather than forcing the installation.

## 14. Attendance code

The instructor repeated this attendance code during the session:

```text
TC automotive
```

Use it only for the session attendance process, if the attendance form is still available.

## 15. Important terminology

| Term | Meaning |
|---|---|
| Automotive cybersecurity | Protecting vehicle systems, communications, software, and data from cyber threats |
| ECU | Electronic Control Unit |
| BCM | Body Control Module |
| ECM | Engine Control Module |
| PCM | Powertrain Control Module |
| ABS | Anti-lock Braking System |
| ESC | Electronic Stability Control |
| TCU | Telematics Control Unit |
| IVI | In-Vehicle Infotainment |
| ADAS | Advanced Driver-Assistance Systems |
| SDV | Software-Defined Vehicle |
| OTA | Over-the-Air update |
| GNSS | Global Navigation Satellite System |
| API | Application Programming Interface |
| CAN | Controller Area Network |
| CAN FD | CAN Flexible Data-Rate |
| LIN | Local Interconnect Network |
| OBD-II | On-Board Diagnostics II |
| FlexRay | Vehicle communication technology designed for predictable, time-controlled communication |
| MOST | Media Oriented Systems Transport |
| SocketCAN | Linux framework for CAN networking |
| vCAN | Virtual CAN interface |
| Attack surface | Interfaces and components that may expose a system to attack |
| Asset | Something valuable that must be protected |
| Trust boundary | A boundary between components or security domains |
| Replay attack | Reuse of a previously captured valid message or request |

## 16. Revision questions and answers

**Q1. What is an ECU?**  
An ECU is an embedded electronic controller that performs a defined vehicle function. It processes inputs and communicates with or controls relevant components.

**Q2. What does the BCM do?**  
The Body Control Module manages body-related functions such as door locks and windows, depending on the vehicle design.

**Q3. What is the role of a TCU?**  
The Telematics Control Unit supports communication between the vehicle and external connected services.

**Q4. What is the central gateway?**  
It connects and routes communication between different in-vehicle networks. It is an important security boundary.

**Q5. What is CAN?**  
CAN is a message-based communication protocol commonly used by ECUs to exchange information inside a vehicle.

**Q6. How is LIN different from Automotive Ethernet?**  
LIN is generally used for lower-speed, lower-cost functions. Automotive Ethernet provides much higher bandwidth for systems that need to transfer larger amounts of data.

**Q7. What is an OBD-II port used for?**  
It provides a standard diagnostic interface that technicians can use to retrieve vehicle diagnostic information and perform supported diagnostic operations.

**Q8. What is an OTA update?**  
An Over-the-Air update delivers software or firmware updates remotely to a vehicle.

**Q9. Why can an infotainment system be an attack surface?**  
It may connect to the internet, mobile devices, applications, and other systems. Its connectivity and software make it important to assess and isolate appropriately.

**Q10. What is a trust boundary?**  
It is a point where data or commands cross between components or security domains. The crossing must be protected with suitable security controls.

**Q11. What is the difference between an asset and an entry point?**  
An asset is something valuable that needs protection. An entry point is an interface through which someone or something can interact with the system.

**Q12. Why should we ask what an attacker can do next?**  
A compromise may be only the first step. Tracing what the compromised component can access helps determine the possible impact on other systems and vehicle functions.

## 17. Key takeaways

1. Modern vehicles combine mechanical systems, electronics, software, networks, and cloud services.
2. ECUs control different vehicle functions.
3. The mobile application, cloud backend, TCU, central gateway, and ECUs form a connected command path.
4. CAN, CAN FD, LIN, Automotive Ethernet, FlexRay, and MOST serve different communication needs.
5. Infotainment, Bluetooth, mobile apps, APIs, USB, OBD-II, OTA updates, and the supply chain can all be relevant attack surfaces.
6. Threat modelling begins by identifying assets, entry points, trust boundaries, and threats.
7. A compromise should be assessed by tracing what an attacker could do next.
8. Day 2 will move towards CAN communication and a virtual SocketCAN lab.

## 18. Transcript accuracy notes

These notes preserve the session's explanations while standardising obvious speech-to-text errors:
- “CAN / canvas / canvas network” is interpreted as **CAN** where the context clearly concerns vehicle communication.
- “CAN FD” is written using its standard spelling.
- “TCU” is expanded as **Telematics Control Unit**.
- “IVI” is expanded as **In-Vehicle Infotainment**.
- “OBD2” is written as **OBD-II**.
- “OTA” is expanded as **Over-the-Air**.
- References to specific vehicle models and example radio frequencies are treated as lecture examples, not universal specifications.

The transcript does not provide a complete technical configuration, exact simulation URL, or full lab setup commands. Those details should be taken from the instructor's slides or official lab package when provided, rather than guessed.
