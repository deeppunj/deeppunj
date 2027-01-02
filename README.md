<h1 align="center">Deep Punj, PhD</h1>
<p align="center">
  <b>Optical engineer · nano-optics PhD · data science and computer vision projects</b>
</p>
<p align="center">
  <a href="https://punjdeep.com/">punjdeep.com</a> ·
  <a href="https://www.linkedin.com/in/deeppunj/">LinkedIn</a> ·
  <a href="https://scholar.google.com/citations?user=aYAGHRoAAAAJ&hl=en">Google Scholar</a> ·
  <a href="mailto:deep.punj@outlook.com">deep.punj@outlook.com</a>
</p>

I build optical systems and work out what their data is saying. At Ghent University I independently designed and built an in vivo retinal photoporation system that combines an OCT system with two nanosecond lasers, and I write the Python programs that control cameras and stages, analyze images and check the optical setups. Before that: Leiden University, IIT Madras, UC Irvine, KAUST and a PhD at Institut Fresnel, with a first-author paper in *Nature Nanotechnology*.

**Open to** data scientist, data analyst, computer vision and optical engineering roles. Based in Ghent, Belgium, and ready to move.

## Selected projects

All personal projects. Each README says where the data comes from, how the result was checked and what it cannot show.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/deeppunj/aerial-vehicle-detection"><img src="https://raw.githubusercontent.com/deeppunj/aerial-vehicle-detection/main/results/09_predictions/P0170_1024_441.jpg" height="210" alt="Parked planes in an aerial photo, each with a detection box"></a><br>
<b><a href="https://github.com/deeppunj/aerial-vehicle-detection">Aerial vehicle detection</a></b><br>
YOLO11 finds planes, ships and large vehicles in public aerial photos (precision 0.91, recall 0.89 on validation photos). A second experiment measures what is lost when the pixels get coarser.<br>
<code>Computer vision</code> <code>YOLO11</code> <code>OpenCV</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/deeppunj/laser-defect-inspection-ml"><img src="https://raw.githubusercontent.com/deeppunj/laser-defect-inspection-ml/main/reports/figures/example_frames.png" height="210" alt="Thermal camera frames of a laser weld"></a><br>
<b><a href="https://github.com/deeppunj/laser-defect-inspection-ml">Laser weld defect inspection</a></b><br>
A Random Forest on thermal camera frames of 97 real welds finds 91% of the bad frames with 5.6% false alarms, always tested on welds it has not seen.<br>
<code>scikit-learn</code> <code>SHAP</code> <code>pytest</code>
</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/deeppunj/fab-reporting-ba"><img src="https://raw.githubusercontent.com/deeppunj/fab-reporting-ba/main/docs/powerbi_report.png" height="210" alt="Power BI report of a simulated pilot line"></a><br>
<b><a href="https://github.com/deeppunj/fab-reporting-ba">Pilot-line production reporting</a></b><br>
A simulated semiconductor line with two planted problems, from raw records to a star schema, SQL measures, a Power BI report and a <a href="https://fab-reporting-ba.streamlit.app">live dashboard</a>.<br>
<code>SQL</code> <code>PostgreSQL</code> <code>Power BI</code>
</td>
<td valign="top">
<a href="https://github.com/deeppunj/battery-dispatch-be"><img src="https://raw.githubusercontent.com/deeppunj/battery-dispatch-be/main/results/representative_dispatch_day.png" height="210" alt="One day of electricity prices with the planned battery schedule"></a><br>
<b><a href="https://github.com/deeppunj/battery-dispatch-be">Belgian electricity prices and battery dispatch</a></b><br>
Ten years of public prices, a next-day forecast and a battery schedule. The price error falls from 23.2 to 17.2 EUR/MWh, yet the battery earns only about one point more: a better forecast is not always worth much.<br>
<code>SQL</code> <code>Databricks</code> <code>CVXPY</code>
</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/deeppunj/sipho-coupler-study"><img src="https://raw.githubusercontent.com/deeppunj/sipho-coupler-study/master/figures/3_chip_to_chip_tolerance.png" height="150" alt="Coupling loss against chip misalignment"></a><br>
<b><a href="https://github.com/deeppunj/sipho-coupler-study">Silicon nitride edge coupler</a></b><br>
Simulation of how precisely a photonic chip must be placed: 96% of chips pass at 0.25 µm scatter, 19% at 1 µm. Extended to a small circuit with an open foundry kit.<br>
<code>Photonics</code> <code>Monte Carlo</code> <code>gdsfactory</code>
</td>
<td valign="top">
<a href="https://github.com/deeppunj/optical-design-lab"><img src="https://raw.githubusercontent.com/deeppunj/optical-design-lab/main/demo_chromatic.png" height="150" alt="Focus position against wavelength for one lens and for two glasses"></a><br>
<b><a href="https://github.com/deeppunj/optical-design-lab">Optical design lab</a></b><br>
Lens design in Python: exact ray tracing, real glass data and an optimiser, cross-checked against Optiland.<br>
<code>Optics</code> <code>SciPy</code> <code>PySide6</code>
</td>
</tr>
</table>

**More projects**

- [Patient finding](https://github.com/deeppunj/patient-finding-synthea): which synthetic patients will be diagnosed with kidney disease next year? The top 10% by risk holds 49% of the cases (PostgreSQL, scikit-learn, MLflow)
- [Cookie Cats A/B test](https://github.com/deeppunj/cookie-cats-ab-test): 90,189 players, and what moving one waiting point did to the number who came back (SciPy, Streamlit)
- [Storm loss model](https://github.com/deeppunj/storm-loss-model): how bad is a rare tornado year in Texas, and can a small local language model read the storm reports? (Monte Carlo, Llama 3.2)
- [US drug shortages](https://github.com/deeppunj/powerbi_fda_drug_shortages): a Power BI dashboard on public FDA data
- [Light engine colorimetry](https://github.com/deeppunj/Optical-Engineering-Portfolio): which colours can a laser and phosphor projector show? (NumPy, [live app](https://colorimetry-interactive-simulator.streamlit.app/))

**Teaching:** [Light meets Data](https://github.com/deeppunj/light-and-data) is a LinkedIn series that explains one data idea at a time through optics and measurement, with the Python code here.

## Tools

| | |
|---|---|
| **At work and in research** | Python (NumPy, pandas, SciPy, Matplotlib), MATLAB, lasers, OCT, confocal and STED microscopy, Lumerical FDTD, COMSOL, FIB and SEM |
| **In personal projects** | SQL (PostgreSQL, Databricks), scikit-learn, YOLO11, OpenCV, MLflow, Streamlit, Power BI, Tableau, Optiland, Git, pytest, GitHub Actions |

<!-- RECENT:START -->
Last update: [smart-microscopy-simulation](https://github.com/deeppunj/smart-microscopy-simulation), 2027-01-01
<!-- RECENT:END -->
