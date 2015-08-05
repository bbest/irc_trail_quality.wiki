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

See [Recommended Desktop 3D Mapping Software](http://copter.ardupilot.com/wiki/common-3d-mapping/#recommended_desktop_3d_mapping_software) and [OpenTopography Tool Registry](http://opentopo.sdsc.edu/gridsphere/gridsphere?cid=contributeframeportlet&gs_action=listTools), especially:

- [OpenDroneMap](http://opendronemap.github.io/odm/): Open Source Toolkit for processing Civilian Drone Imagery. Scroll to bottom of README for more on installation and running. Also see:
  - [2015 FOSS4G presentation (pdf)](https://github.com/OpenDroneMap/presentations/raw/master/foss4gna2015/foss4gna_odm_2015_mather.pdf
  - [OpenDroneMap/odm_data_apt](https://github.com/OpenDroneMap/odm_data_apt) Trail (sidewalk) OpenDroneMap test dataset.
  - [Announcing OpenDroneMap — Software for civilian (and humanitarian?) UAS post processing « Smathermather's Weblog](https://smathermather.wordpress.com/2014/09/15/announcing-opendronemap-software-for-civilian-and-humanitarian-uas-post-processing/): process from unreferenced overlapping photos to an unreferenced point cloud. Directions are included in the repo to create a mesh and UV textured mesh as the subsequent steps, but the aim is to have this all automated in a single work flow.
- [Pix4Dmapper, Buy or Rent](https://pix4d.com/buy_rent/)

## Other Resources
- Post-processing tutorials
  - [Tutorials for UAV Image Post Processing](http://flightriot.com/tutorials/post-processing/)
  - [Creating Maps From Drone Imagery | Mapbox](https://www.mapbox.com/blog/processing-drone-imagery/)
- Companies doing drone work:
  - [Mavrx inc](http://www.mavrx.co/): "From pixels to profits. Optimize inputs and take timely actions,
based on powerful imagery-based analysis." Bren grad [Noelle Phares](https://www.linkedin.com/pub/noelle-phares/6a/683/a06) working there now.
  - [DroneDeploy](https://www.dronedeploy.com): apps for agricultural NDVI to mining volumetric differencing
  - [Drone Mapper Imagery Processing](https://dronemapper.com/)
- Conservation drone applications, especially with TNC
  - [ConservationDrones.org](http://conservationdrones.org/): great resource for DIY drones and conservation applications
  - [Nature Conservancy of Canada using drone to map Pugwash River Estuary - Local - Cumberland News Now](http://www.cumberlandnewsnow.com/News/Local/2014-10-27/article-3918270/Nature-Conservancy-of-Canada-using-drone-to-map-Pugwash-River-Estuary/1)
  - [Innovation: Drone Mapping of Coral Reefs and Coastal Zone | Cool Green Science](http://blog.nature.org/science/2014/08/11/innovation-drone-mapping-of-coral-reefs-and-the-coastal-zone/?utm_campaign=social.nature&utm_medium=social&utm_source=facebook&utm_content=1408035143)
  - [Why Americans should give drones a chance - The Washington Post](http://www.washingtonpost.com/news/innovations/wp/2015/01/06/why-americans-should-give-drones-a-chance/)
  - [Conservation Goes High Tech - The Nature Conservancy, California](https://www.conserveca.org/our-stories/all/2-blog/178-using-technology-to-save-the-planet)
  - [Of Drones and Cranes: UAV Technology Aids Bird Conservation | Cool Green Science](http://blog.nature.org/science/2014/03/06/drones-uav-sandhill-cranes-california-wetlands/)
  - [Green Tech: Remote-Controlled Conservation | Cool Green Science](http://blog.nature.org/science/2013/02/11/tech-remote-controlled-conservation/)

## Drone Hardware
- [DJI](http://www.dji.com) is the leader in the field, with the latest being the [Phantom 3 series](http://www.dji.com/products/phantom-3-series). All integrated.
- [3D Robotics](http://3drobotics.com/solo-drone/). Like their [Solo](http://3drobotics.com/solo-drone/) because gimble and camera separate catering to GoPro cameras, with ability to use iphone / ipad. So individual technology can upgrade without needing whole new drone.
- Expect to see a GoPro drone by early 2015, so might want to hold off on above purcahases. See [Why GoPro Decided To Build A Drone - Forbes](http://www.forbes.com/sites/ryanmac/2015/06/12/why-gopro-decided-to-build-a-drone/).
- For kicks and giggles, check out [Lily - The Camera That Follows You](https://www.lily.camera/)

## Notes on TNC IRC Process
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
