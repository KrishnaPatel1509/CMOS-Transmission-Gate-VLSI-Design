
<h1 align="center">CMOS Transmission Gate Based VLSI Design</h1>

<h3 align="center">
  Five-Input Combinational Logic Implementation
  Using CMOS Transmission Gates
</h3>

<p align="center">
  <b>VLSI Design Project | Institute of Technology, Nirma University</b>
</p>



<p align="center">
  <img src="https://img.shields.io/badge/Domain-VLSI%20Design-00599C?style=for-the-badge">
  <img src="https://img.shields.io/badge/Technology-CMOS%200.12%C2%B5m-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Software-Microwind%203.0-167DAD?style=for-the-badge">
  <img src="https://img.shields.io/badge/Logic-Transmission%20Gate-248A73?style=for-the-badge">
</p>

<hr>

<h2>📌 Project Overview</h2>

<p>
This project focuses on the CMOS implementation of a five-input
combinational logic function using <b>transmission-gate-based
circuit design</b>.
</p>

<p>
The implementation involves Boolean optimization, multiplexer-based
logic realization, transistor-level design, CMOS physical layout
and transient analog simulation using <b>Microwind 3.0</b>.
</p>

<h2>🎯 1. Design Objective</h2>

<p>The objective is to implement the following Boolean function:</p>

<h2 align="center">
  Y = (AB + BC + CE)F
</h2>

<p align="center">
  <b>Inputs:</b> A, B, C, E, F
  <br>
  <b>Output:</b> Y
</p>

<h2>⚙️ 2. Boolean Optimization</h2>

<p><b>Original Boolean expression:</b></p>

<p align="center">
  <code>Y = (AB + BC + CE)F</code>
</p>

<p><b>Factoring and simplification:</b></p>

<p align="center">
  AB + BC = B(A + C)
  <br><br>
  G = B(A + C) + CE
</p>

<p><b>2:1 Multiplexer representation:</b></p>

<p align="center">
  <code>G = B(A + C) + B'(CE)</code>
  <br><br>
  <code>Y = G · F</code>
</p>

<p>
Here, B acts as the select signal of the multiplexer,
while A+C and CE form the two data inputs.
</p>

<h2>🔌 3. Design Architecture</h2>

<table align="center" width="100%">
  <tr>
    <th>Design Stage</th>
    <th>Function</th>
  </tr>
  <tr>
    <td>OR Logic</td>
    <td>Generates A + C</td>
  </tr>
  <tr>
    <td>AND Logic</td>
    <td>Generates CE</td>
  </tr>
  <tr>
    <td>2:1 Multiplexer</td>
    <td>Selects between the two logic paths using B</td>
  </tr>
  <tr>
    <td>Output Stage</td>
    <td>Combines G with F to generate Y</td>
  </tr>
</table>

<h2>🖥️ 4. Physical CMOS Layout</h2>

<p>
The following image shows the actual physical layout
implemented and captured using Microwind 3.0.
</p>

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/d1b54eb6-1ab6-48e3-913e-64cab83310b6"
    alt="Actual CMOS Transmission Gate Physical Layout"
    width="100%"
  />
</p>

<p align="center">
  <i>Figure 1. Actual CMOS physical layout and transistor interconnections.</i>
</p>
<h2>📊 5. Design Specifications</h2>

<table align="center" width="100%">
  <tr>
    <th>Parameter</th>
    <th>Specification</th>
  </tr>
  <tr>
    <td>Design Category</td>
    <td>Combinational CMOS Logic</td>
  </tr>
  <tr>
    <td>Number of Inputs</td>
    <td>5</td>
  </tr>
  <tr>
    <td>Number of Outputs</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Logic Technique</td>
    <td>Transmission Gate</td>
  </tr>
  <tr>
    <td>CMOS Technology</td>
    <td>0.12 µm</td>
  </tr>
  <tr>
    <td>Metal Layers</td>
    <td>6</td>
  </tr>
  <tr>
    <td>Supply Voltage</td>
    <td>1.20 V</td>
  </tr>
  <tr>
    <td>Design Software</td>
    <td>Microwind 3.0</td>
  </tr>
  <tr>
    <td>Simulation Type</td>
    <td>Analog Transient</td>
  </tr>
</table>

<h2>📈 6. Simulation Results</h2>

<p>
The circuit was evaluated using transient analog simulation
to analyse its functional behaviour and electrical performance.
</p>

<table align="center" width="100%">
  <tr>
    <th>Performance Parameter</th>
    <th>Reported Result</th>
  </tr>
  <tr>
    <td>Average Power Dissipation</td>
    <td><b>24.126 µW</b></td>
  </tr>
  <tr>
    <td>Typical Settled Transition Delay</td>
    <td><b>7–15 ps</b></td>
  </tr>
  <tr>
    <td>Initial Settling Events</td>
    <td>68 ps and 131 ps</td>
  </tr>
  <tr>
    <td>Supply Voltage</td>
    <td>1.20 V</td>
  </tr>
</table>

<p>
The simulated output was checked against the expected
logic behaviour for the applied input combinations.
</p>

<p>
<i>Note: These are reported simulation results, not measured
silicon performance.</i>
</p>

<h2>🔄 7. Project Workflow</h2>

<table align="center" width="100%">
  <tr>
    <td align="center">1️⃣ <b>Boolean Function</b></td>
  </tr>
  <tr><td align="center">⬇</td></tr>
  <tr>
    <td align="center">2️⃣ <b>Boolean Optimization</b></td>
  </tr>
  <tr><td align="center">⬇</td></tr>
  <tr>
    <td align="center">3️⃣ <b>Gate-Level Architecture</b></td>
  </tr>
  <tr><td align="center">⬇</td></tr>
  <tr>
    <td align="center">4️⃣ <b>Transistor-Level Design</b></td>
  </tr>
  <tr><td align="center">⬇</td></tr>
  <tr>
    <td align="center">5️⃣ <b>Stick Diagram</b></td>
  </tr>
  <tr><td align="center">⬇</td></tr>
  <tr>
    <td align="center">6️⃣ <b>Microwind Physical Layout</b></td>
  </tr>
  <tr><td align="center">⬇</td></tr>
  <tr>
    <td align="center">7️⃣ <b>Transient Simulation</b></td>
  </tr>
  <tr><td align="center">⬇</td></tr>
  <tr>
    <td align="center">8️⃣ <b>Performance Analysis</b></td>
  </tr>
</table>

<h2>🧠 8. Technical Concepts</h2>

<ul>
  <li>Boolean Algebra and Logic Optimization</li>
  <li>CMOS Logic Design</li>
  <li>PMOS and NMOS Transistor Operation</li>
  <li>Transmission Gate Implementation</li>
  <li>2:1 Multiplexer Architecture</li>
  <li>CMOS Stick Diagrams</li>
  <li>Physical Layout Design</li>
  <li>Propagation Delay Analysis</li>
  <li>Power Dissipation Analysis</li>
</ul>

<h2>🛠️ 9. Tools and Technologies</h2>

<p align="center">
  <img src="https://img.shields.io/badge/Microwind-3.0-167DAD?style=flat-square">
  <img src="https://img.shields.io/badge/CMOS-0.12%20µm-blue?style=flat-square">
  <img src="https://img.shields.io/badge/PMOS-NMOS-green?style=flat-square">
  <img src="https://img.shields.io/badge/Transmission-Gate-orange?style=flat-square">
  <img src="https://img.shields.io/badge/VLSI-Design-00599C?style=flat-square">
</p>

<h2>📁 10. Repository Structure</h2>

<pre>
CMOS-Transmission-Gate-VLSI-Design/
│
├── README.md
│
├── assets/
│   ├── main-microwind-layout.webp
│   └── logic-architecture-illustration.webp
│
├── design-files/
│
├── simulation/
│
└── docs/
    └── VLSI_CMOS_Design_Report_Krishna_Patel.docx
</pre>

<h2>🎓 11. Learning Outcomes</h2>

<p>
This project provided practical exposure to the complete
CMOS design process, from Boolean expression optimization
to transistor-level implementation and physical layout.
</p>

<p>
It strengthened my understanding of transmission-gate logic,
CMOS transistor behaviour, Microwind layout development
and simulation-based performance analysis.
</p>

<hr>

<h2 align="center">👨‍💻 Author</h2>

<h3 align="center">Krishna B. Patel</h3>

<p align="center">
  Electronics and Communication Engineering
  <br>
  Institute of Technology, Nirma University
</p>

<table align="center" width="100%">
  <tr>
    <th>Project Information</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>Subject</td>
    <td>VLSI Design</td>
  </tr>
  <tr>
    <td>Roll Number</td>
    <td>25BEC519</td>
  </tr>
  <tr>
    <td>Project Guide</td>
    <td>Purvi Patel</td>
  </tr>
  <tr>
    <td>Institution</td>
    <td>Nirma University</td>
  </tr>
  <tr>
    <td>Academic Project</td>
    <td>September 2026</td>
  </tr>
</table>

<br>

<p align="center">
  <b>Designed and Implemented by Krishna B. Patel</b>
  <br>
  <i>Exploring CMOS Design, Logic Optimization and VLSI Implementation.</i>
</p>
