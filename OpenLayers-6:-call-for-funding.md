The **Openlayers Development Association<a href="#footnote1"><sup>1</sup></a>** asked the OpenLayers core developers to publish a call for funding:
<hr>
The Openlayers project has been developed and maintained since the last major crowdfunded version 3 by dedicated companies and enthusiast developers. The project has seen numerous contributions and has achieved a major refactoring (ol5), using the new opportunities of Javascript ES6 modules. The library can now be used with your choice of ES Module bundler, and all dependencies on the Closure Compiler have been removed.

Major contributions aiming to support Vector Tiles according to the Mapbox specifications were added to the library. The advantages of Vector Tiles are significant, both in terms of data processing and from the client perspective, such as user-centric map display, performance gains and offline use.

The next major development initiative is aimed at improving the user experience with Vector Tile layers, reworking the strategy for tile loading, parsing, and rendering. This involves a major refactoring. We first introduced a new composite render where the layer is now responsible of its own rendering, delegating final composition to the browser. Technical investigations have demonstrated that there is a great potential for improvement, and that the overall library would benefit from the identified work as well. Additional contributions will focus on pure performance improvement by enabling webworkers to parallelize data download, processing and rendering. This would also open doors for advances in other contexts, new WebGL heatmap layer is a great exemple.

Swisstopo, the Swiss Federal Office of Topography, Switzerland's national mapping agency supports the endeavor by granting the Openlayers Development Association USD 150’000.-. This contribution enables to progress at a much faster pace towards the next major release (Openlayers 6) which should be available end-February 2019.

A code sprint has been held at the end of November. 6 Openlayers developers worked intensively on the layer rendering refactoring. A significant amount of work related to the vector tiles is still ongoing and needs to be accomplished:

* Provide a metrics testbed
* Move to composite rendering
* Refactor replay instructions to prepare for webworkers
* New rendering tests integration
* Add Mapbox-gl as an Openlayers layer
* Complete WebGL refactoring
* Discuss about offscreen canvas


The Openlayers Development Association is reaching out for additional financial support in order to achieve the vector tiles work as well as to help cover important items such as:

* Add type checking,
* Rework the test suite,
* New api documentation
* New website


If you are a user of Openlayers, if this library is important to your business, you are encouraged to join this one time call for funding targeting Vector Tiles or to support on a long-term basis the maintenance and further developments of the Openlayers project. This is the only way to ensure this open source mapping library stays up-to-date and provides a long-term top-notch solution for users aiming at avoiding software vendor lock, such as the one provided by proprietary software editors or SaaS providers ones.

So please donate to the Openlayers association, make sure your services provider contributes to Openlayers with contributors and frequent contributions, subscribe to Openlayers maintenance packages or get your development team involved in the community. Our goal is to match Swisstopo’s grant, i.e. that the broad community contributes up to 150kUSD!

For more information about this call for funding, please contact by mail: ol6-funding@googlegroups.com

<p align="center">
<img width="349" height="372" src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQIK1aPIvn8JCbJbv3V0DaJf21WdSGh4dDgvSxsbHx4PmDX8UIdT41uzJj-MKGHAWQKzYOQ--ZmagBY/pubchart?oid=1637194985&format=image">
</p>

## THANK YOU

We would like to thank our supporters for participating to this call for funding. Their commitment is of great help and very appreciated. THANK YOU!

* [swisstopo](https://www.swisstopo.admin.ch/)
* [Amt für Raumentwicklung, Geoinformation, Kanton Zürich](http://geoinformation.zh.ch)
* [Landesamt für Digitalisierung,  Breitband und Vermessung Bayern](https://www.ldbv.bayern.de/)
* [Amt für Vermessung und Geoinformation, Kanton Schwyz](https://www.sz.ch/behoerden/vermessung-geoinformation/avg-startseite.html/72-416-414-1729)
* [Grundbuch- und Vermessungsamt, Kanton Basel-Stadt](https://www.geo.bs.ch/)
* [SwitzerlandMobility](https://www.schweizmobil.ch)
* [SITN République et Canton de Neuchâtel](https://www.ne.ch/autorites/DDTE/SGRF/SITN/Pages/accueil.aspx)
* [NIS AG](http://nis.ch/)
* [Amt für Geoinformation, Kanton Thurgau](https://geoinformation.tg.ch/) CHF 5,000
* [Amt für Geoinformation, Kanton Basel-Landschaft](http://www.agi.bl.ch/) CHF 5,000
* [CartoJuraLéman](https://cjl.ch/)
* [Ville de Nyon](https://www.nyon.ch/) USD 3,000
* [Ville de Vevey](http://www.vevey.ch/)
* [Gaia3D](http://www.gaia3d.com) USD 1,000
* [OSGeo:UK](https://uk.osgeo.org/) USD 1,000
* [ALTA](https://www.alta.is/)
<hr>
The OpenLayers core developers would like to thank the Openlayers Development Association for organizing this effort, and all backers for their contributions.
<br><br>
<a name="footnote1"><sup>1</sup></a> Not affiliated with the OpenLayers project.