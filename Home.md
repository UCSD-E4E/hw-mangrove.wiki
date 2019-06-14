# CSE 145/237D Mangrove Team
Team members:

Dillon Hicks, Mark Liu, Kathy Qi, Jeremy Smith

Code and subproject-specific documents are stored under gps and canopy_height respectively.

Presentations and project-wide documents are stored in their own directories.

### Abstract
Mangroves are an important part of our environment as they contribute to sequestering carbon from the atmosphere, sheltering the coast from destructive waves, and providing habitats for delicate ecosystems. To aid in the conservation of mangrove forests, precise location and biomass measurements provide valuable information directly related to the estimated economic and environmental impact of the forest. Thus, our projects focused on providing low-cost and accurate methods of acquiring canopy heights estimations and mangrove geolocation. 

### Motivations and Scope
The two devices in our project, the Real-time kinematic (RTK) GPS Device and the Canopy Height Sensor Pod, were developed to solve two issues in our mangrove field expeditions workflow. The methods to receive both of these measurements were very primitive and resulted in inaccurate measurements. Building these two devices enable us and our collaborators to gain accurate measurements of mangrove geolocation and mangrove canopy height to reduce error in measurements such as mangrove biomass estimations. 

In order to take measurements of each mangrove site, scientists need to track where they have been and their current location. Geolocation provides important information about which sites have been surveyed and how far the researchers still have to go. Currently, we are using a portable, handheld Garmin GPS to document coordinates that is easy to carry into the field and water proof. However, this GPS has an error range of about 10 meters which is further exacerbated by working under dense vegetation (Support.garmin.com). Since the measured areas are only about 4 m2, this range yields large deviations from the true result. 

	Previous studies that monitor and map mangrove forests do not keep precise GPS points of their surveyed sites, with an error range of up to 15 meters (Simard et al, 2012, Jachowski et al, 2013). By collecting accurate geolocation data, we can reasonably track all the surveyed plots that have been conducted in the forest to verify our drone collected data.

	We proposed using an RTK GPS in the mangroves to obtain measurements down to centimeter level precision This device is extremely accurate, but it is also susceptible to water and mud (Errors and (RTK), 2019), and is too cumbersome to use in the mangrove ecosystem. Consumer grade outdoor GPS devices can withstand the difficulties of the mangroves, but these devices lack the ability to give an accurate geolocation of mangroves under the thick canopy. Standard survey grade RTK systems Our system stores the device in a water-proof pelican case, protecting the RTK and provides researchers a relatively low-cost, robust method of obtaining real time location. 

Canopy height measurements of mangrove forests can be used to estimate the biomass of the forest - a variable with direct impact on the economic and environmental impact of the forest. Despite the importance of biomass measurements, existing methods are prohibitively expensive, unacceptably inaccurate, or unwieldy to use.

	One important variable for the biomass calculation is the height of the canopy. To cross-validate the data calculated using the Digital Elevation Model. The current method of measuring canopy height involves the stack of PVC pipes to get an approximation through the summation of PVC pipe length. We would then come up with to approaches to measuring canopy height: top-down and bottom up.

	Current methods of estimating canopy height used by other facilities involve using an airborne drone equipped with Light Detection and Ranging (LiDAR) (Simard et al., 2006), (Lee and Fatoyinbo, 2015), (Fatoyinbo and Simard, 2012).  However, each study reports root mean squared errors ranging from around 1 meter (Lee and Fatoyinbo, 2015) to 3.55 meters (Fatoyinbo and Simard, 2012). Although our current PVC approach is too unwieldy to continue and fails to scale to canopy heights larger than around 10 meters, it results in a much more accurate measurement, within 1 meter. Additionally, drones powerful enough to deploy large LiDAR systems tend to be too expensive to use on a large scale, and may require up to three operators - the pilot (flies the drone), the data manager (handles the payload and records data), and the visual observer (watches for potential safety issues and assists pilot with general operations). Quality LiDAR drone systems may cost upwards of $50,000, potentially reaching as much as $250,000.

	Our work involves proposing a low-cost, low-power, and accurate method to measure canopy heights. We present a sensor pod deployable by telescopic pole to improve upon our existing methods and allow for better scalability.
