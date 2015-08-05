Welcome to the irc_trail_quality wiki!

Here are some tips for getting started

## Github for exchanging files and code
Just created a Github repository at [github.com/bbest/irc_trail_quality](https://github.com/bbest/irc_trail_quality). Once you sign up for an account at [github.com](http://github.com), I can add you as a collaborator. Then you can download and upload files using the github app either for [windows](https://windows.github.com/) or [mac](https://mac.github.com/). See [Getting your project on GitHub · GitHub Guides](https://guides.github.com/introduction/getting-your-project-on-github/)

## Fisheye correction

I like using [**ImageMagick**](http://www.imagemagick.org) (see [install](http://www.imagemagick.org/script/binary-releases.php)) because it can convert images many images at once and can be scripted. Once installed, try [Fred's ImageMagick Scripts: DEFISHEYE](http://www.fmwconcepts.com/imagemagick/defisheye/index.php) to correct for fisheye distortion in an image. There are lots of parameters to tweak. You might also want to look at the $30 [**RectFish**](http://www.acapixus.dk/software/rectfish/) app.

## Georectification

Check out these resources:
- [Fundamentals of georeferencing a raster dataset](http://resources.arcgis.com/en/help/main/10.1/index.html#//009t000000mn000000)
- [Georeferencing in ArcMap Tutorial](https://www.youtube.com/watch?v=PHtxbpboDro)

You'll need to define "control points" where you recognize a feature (eg tree, boulder, trail edge) from the photo for which you can assign a GPS point based on in the field measurement or using the background imagery from Google Earth or ArcMap.

## Mosaic images

Once you're images are individually georectified, you'll want to bring them together to form an image mosaic. Check out more on how to do this in ArcMap with [What is a mosaic dataset?](http://resources.arcgis.com/en/help/main/10.1/index.html#/What_is_a_mosaic_dataset/009t00000037000000/).

## Volumetric analysis

See [Recommended Desktop 3D Mapping Software](http://copter.ardupilot.com/wiki/common-3d-mapping/#recommended_desktop_3d_mapping_software], especially:

- [OpenDroneMap](http://opendronemap.github.io/odm/): pen Source Toolkit for processing Civilian Drone Imagery. Scroll to bottom of README for more on installation and running. Also see [2015 FOSS4G presentation (pdf) ](https://github.com/OpenDroneMap/presentations/raw/master/foss4gna2015/foss4gna_odm_2015_mather.pdf).

## Other Resources
- Companies doing drone work
  - [Mavrx inc](http://www.mavrx.co/): "From pixels to profits. Optimize inputs and take timely actions,
based on powerful imagery-based analysis." [Noelle Phares](https://www.linkedin.com/pub/noelle-phares/6a/683/a06) working there now.
  - [DroneDeploy](https://www.dronedeploy.com): apps for agricultural NDVI to mining volumetric differencing
- Conservation drone applications, especially with TNC
  - [ConservationDrones.org](http://conservationdrones.org/): great resource for DIY drones and conservation applications
  - [Nature Conservancy of Canada using drone to map Pugwash River Estuary - Local - Cumberland News Now](http://www.cumberlandnewsnow.com/News/Local/2014-10-27/article-3918270/Nature-Conservancy-of-Canada-using-drone-to-map-Pugwash-River-Estuary/1)
  - [Innovation: Drone Mapping of Coral Reefs and Coastal Zone | Cool Green Science](http://blog.nature.org/science/2014/08/11/innovation-drone-mapping-of-coral-reefs-and-the-coastal-zone/?utm_campaign=social.nature&utm_medium=social&utm_source=facebook&utm_content=1408035143)
  - [Why Americans should give drones a chance - The Washington Post](http://www.washingtonpost.com/news/innovations/wp/2015/01/06/why-americans-should-give-drones-a-chance/)
  - [Conservation Goes High Tech - The Nature Conservancy, California](https://www.conserveca.org/our-stories/all/2-blog/178-using-technology-to-save-the-planet)
  - [Of Drones and Cranes: UAV Technology Aids Bird Conservation | Cool Green Science](http://blog.nature.org/science/2014/03/06/drones-uav-sandhill-cranes-california-wetlands/)
  - [Green Tech: Remote-Controlled Conservation | Cool Green Science](http://blog.nature.org/science/2013/02/11/tech-remote-controlled-conservation/)

## Drone Companies
- [DJI](http://www.dji.com) is the leader in the field, with the latest being the [Phantom 3 series](http://www.dji.com/products/phantom-3-series). All integrated.
- [3D Robotics](http://3drobotics.com/solo-drone/). Like their [Solo](http://3drobotics.com/solo-drone/) because gimble and camera separate catering to GoPro cameras, with ability to use iphone / ipad. So individual technology can upgrade without needing whole new drone.
- Expect to see a GoPro drone by early 2015, so might want to hold off on above purcahases. See [Why GoPro Decided To Build A Drone - Forbes](http://www.forbes.com/sites/ryanmac/2015/06/12/why-gopro-decided-to-build-a-drone/).
- For kicks and giggles, check out [Lily - The Camera That Follows You](https://www.lily.camera/)

## Notes on TNC Process
- Zach Prestige? from TNC
- SD TNC owns 2 drones, GIS analyst has knowledge. Using free [Pix4D](https://pix4d.com/buy_rent/) to stitch photos, but trouble with fisheye images. Haven't given sufficient resources in house, so considering hand off externally.
- taking measurements on how trails changing on protected area ranches. trail width. changing trail depth, erosion issues, trailside vegetation. seed spread through hikers, opening up canopy layer for diff't invasives, etc. 5 yrs of data collection. Graham last summer. looking at using drones. Q's on how changing: trail widths, adjacent veg, trail depth. wash away of outside. High res DEM? eg 15 cm washout from trail. volumetric. mining app via UCSB.
- study case for trails, initial flyover in March. not georeferenced. swapped out with fish eye lens to get higher res photos. how to stitch without fisheye.
- gps w/ timestamp, img w/ timestamp, so img to gps. clocks have to be synchronized. DJI phantom 3. 3DRobotics open source API.
- elevation to determine level of distortion from imagery.
- gps have error of ~2 meters. imagery stitching
- correct fisheye first. imagemagick scripts.
- any metadata in jpeg? iPhotos / Photos
- shapefile? any other recorded file from drone mapping
- ArcMap, Google Earth. Add a point.
- red pie trays in advance when shooting
- steve schill caribbean


* [Inbox (3,748) - bbest@nceas.ucsb.edu - NCEAS Mail](https://mail.google.com/mail/u/1/#inbox)
* [Inbox – bdbest@gmail.com](https://inbox.google.com/u/0/search/berry?pli=1)
* [questions about UAV basics - bdbest@gmail.com - Gmail](https://mail.google.com/mail/u/0/#search/eliza/14ee5560bf0997bb)
* [Google Calendar - Week of Aug 10, 2015](https://www.google.com/calendar/render??#main_7%7Cweek-2+23306+23312+23308)
* [Create New Page · bbest/irc_trail_quality Wiki](https://github.com/bbest/irc_trail_quality/wiki/_new)
* [Georeferencing in ArcMap Tutorial - YouTube](https://www.youtube.com/watch?v=PHtxbpboDro)
* [ArcGIS Help 10.1 - Fundamentals of georeferencing a raster dataset](http://resources.arcgis.com/en/help/main/10.1/index.html#//009t000000mn000000)
* [Reducing Ship Strikes to North Atlantic Right Whales :: NOAA Fisheries](http://www.nmfs.noaa.gov/pr/shipstrike/)
* [Ship Strike Reduction :: Greater Atlantic Regional Fisheries Office](http://www.greateratlantic.fisheries.noaa.gov/protected/shipstrike/)
* [More Information on Right Whale Ship Strikes :: NOAA Fisheries](http://www.nmfs.noaa.gov/pr/shipstrike/archive.htm)
* [zach tnc - Google Search](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=zach%20tnc)
* [Zach Ferdana | LinkedIn](https://www.linkedin.com/pub/zach-ferdana/52/62a/629)
* [DroneDeploy - Simple Fast Drone Software for Business](https://www.dronedeploy.com/)
* [open source drone mapping - Google Search](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=open+source+drone+mapping)
* [Drone Mapper Products and Services | Drone Mapper Imagery Processing](https://dronemapper.com/products)
* [Pix4Dmapper, Buy or Rent](https://pix4d.com/buy_rent/)
* [OpenDroneMap About](http://opendronemap.github.io/odm/pages/about.html)
* [NSF OpenTopography Facility | Home](http://opentopography.org/)
* [NSF OpenTopography Facility](http://opentopo.sdsc.edu/gridsphere/gridsphere?cid=contributeframeportlet&gs_action=listTools)
* [NSF OpenTopography Facility | Home](http://opentopography.org/)
* [OpenDroneMap/odm_data_apt](https://github.com/OpenDroneMap/odm_data_apt)
* [Creating Maps From Drone Imagery | Mapbox](https://www.mapbox.com/blog/processing-drone-imagery/)
* [Drone Mapping - Tutorials - Post Processing - User Community](http://flightriot.com/)
* [aerial - Are there any open source tools for the processing of UAV images? - Geographic Information Systems Stack Exchange](http://gis.stackexchange.com/questions/79403/are-there-any-open-source-tools-for-the-processing-of-uav-images)
* [Public Lab: OpenDroneMap: Open Source Toolkit for processing Civilian Drone Imagery gets orthophotos](http://publiclab.org/notes/smathermather/12-23-2014/opendronemap-open-source-toolkit-for-processing-civilian-drone-imagery-gets-orthophotos)
* [common-3d Mapping | Copter](http://copter.ardupilot.com/wiki/common-3d-mapping/)
* [OpenDroneMap odm_data_apt - Google Search](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=OpenDroneMap+odm_data_apt&start=10)
* [Announcing OpenDroneMap — Software for civilian (and humanitarian?) UAS post processing « Smathermather's Weblog](https://smathermather.wordpress.com/2014/09/15/announcing-opendronemap-software-for-civilian-and-humanitarian-uas-post-processing/)
* [odm_data_apt/README.md at master · OpenDroneMap/odm_data_apt](https://github.com/OpenDroneMap/odm_data_apt/blob/master/README.md)
* [OpenDroneMap](https://github.com/OpenDroneMap)
* [OpenDroneMap/presentations](https://github.com/OpenDroneMap/presentations)
* [OpenDroneMap/OpenDroneMap](https://github.com/OpenDroneMap/OpenDroneMap)
* [OpenDroneMap/odm_data](https://github.com/OpenDroneMap/odm_data)
* [qwesda/BundlerTools](https://github.com/qwesda/BundlerTools)
* [OpenDroneMap/OpenDroneMap](https://github.com/OpenDroneMap/OpenDroneMap)
* [Issues · OpenDroneMap/odm_data_apt](https://github.com/OpenDroneMap/odm_data_apt/issues)


* [tnc drone mapping - Google Search](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=tnc%20drone%20mapping)
* [Innovation: Drone Mapping of Coral Reefs and Coastal Zone | Cool Green Science](http://blog.nature.org/science/2014/08/11/innovation-drone-mapping-of-coral-reefs-and-the-coastal-zone/)
* [Drones | Cool Green Science](http://blog.nature.org/science/tag/drones/)
* [Conservation Goes High Tech - The Nature Conservancy, California](https://www.conserveca.org/our-stories/all/2-blog/178-using-technology-to-save-the-planet)
* [Why Americans should give drones a chance - The Washington Post](http://www.washingtonpost.com/news/innovations/wp/2015/01/06/why-americans-should-give-drones-a-chance/)
* [(6) Drone Mapping of Coral Reefs and the Coastal... - Athena Consulting, Palm Beach](https://www.facebook.com/Athena.Consulting/posts/888639534499522)
* [Nature Conservancy of Canada using drone to map Pugwash River Estuary - Local - Cumberland News Now](http://www.cumberlandnewsnow.com/News/Local/2014-10-27/article-3918270/Nature-Conservancy-of-Canada-using-drone-to-map-Pugwash-River-Estuary/1)
* [conservationdrones.org](http://conservationdrones.org/)
* [drone trail methods - Google Search](https://www.google.com/search?q=drone+trail+quality&oq=drone+trail+quality&aqs=chrome..69i57.5202j0j1&sourceid=chrome&es_sm=91&ie=UTF-8#q=drone+trail+methods)
* [Sports, Drones, and Follow-Me Aerial Action Imagery: A State of the Industry | DC Rainmaker](http://www.dcrainmaker.com/2015/02/drone-sports-usage.html)
* [Amazon.com: drones: Toys & Games](http://www.amazon.com/gp/search/ref=as_li_ss_tl?fst=as:off&rh=n:165793011,k:drones&keywords=drones&ie=UTF8&qid=1431246529&rnid=2941120011&linkCode=sl2&tag=mpspringer00-20&linkId=UNRLQAXRACPUTF5Y)
* [Drone Remote Surveillance System - Scout Camera and Integrated Remote Operating System FREE S&H STC-DRNSYS1. Drone Digital Cameras.](http://www.opticsplanet.com/drone-remote-surveillance-sysytem.html)
* [15 Ridiculously Cool RC Drones For Sale - Faveable - The Best Men's Stuff Online. Men’s Style, Gadgets, Watches & More.](http://faveable.com/articles/74/best-rc-drones)
* [Ghost Drone: Aerial filming has never been easier! | Indiegogo](https://www.indiegogo.com/projects/ghost-drone-aerial-filming-has-never-been-easier#/story)
* [TrailMethods](http://trailmethods.com/)
* [How It Works: A Self-Tracking Drone | Popular Science](http://www.popsci.com/how-it-works-self-tracking-drone)
* [The Drone Report: Do Unmanned Aerial Systems Have a Place in Hunting and Fishing? | Field & Stream](http://www.fieldandstream.com/articles/hunting/2014/03/drone-report-do-unmanned-aerial-systems-have-place-hunting-and-fishing)
* [Do drones belong on the hunt? | goHUNT](http://www.gohunt.com/read/do-drones-belong-on-the-hunt)
* [Creating Drone Images and Panoramas](http://www.arachnoid.com/drones/drone_images.html)