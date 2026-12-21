# New Jersey Libraries and Income Interactive Map

Library dataset obtained from Public Libraries Survey.

The data provided by this website is a list of all the libraries in the country as of 2024. It is an extensive list including addresses, number of staff, locations for each branch, staff income, etc. Based on the website, libraries self report on an annual basis.

The dataset was in CSV format. Since they collect data from all 50 states, I filtered by New Jersey. This organization provided confident addresses and had a column to indicate how confident they were of the address.

The biggest issue was determining if all libraries in New Jersey are providing information because only two libraries are listed for Ocean County even though there are plenty more.

The goal is to see how many libraries there are compared to the senior population (65+) and if income also plays a role in how many libraries there are.

NJ Census Tract data from: NHGIS (Jonathan Schroeder, David Van Riper, Steven Manson, Grace Cooper, Zachary Krause, Tracy Kugler, Tsu Zhu, and Steven Ruggles. IPUMS National Historical Geographic Information System: Version 21.0. Minneapolis, MN: IPUMS. 2026. http://doi.org/10.18128/D050.V21.0

Note: interactive map was too large MB, used Copilot to help with loading it into repository.

<iframe src="income_libraries.html" width="100%" height="550" style="border:none;"></iframe>

This map can be explored on its own web page [here](income_libraries.html)

<section class="photo-gallery">
  <h2>Static maps</h2>
  <div class="gallery-grid">
    <img src="count of libraries.png">
    <img src="libraries by age and county.png">
    <img src="nj tracts and income.png">
  </div>
</section>
