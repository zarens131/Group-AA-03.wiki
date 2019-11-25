# Starfish Population
## Project Sea Star
###### Arya (aryagoel@uw.edu), Zachary (zarens@uw.edu), Nicholas (nwick@uw.edu)
###### Info-201 Technical Foundations of Informatics 
###### The Information School University of Washington 
###### Autumn 2019
Seastar populations along the west coast have been declining at an alarming rate. The ecosystem is a direct stakeholder and the indirect being people who live off the ocean’s ecosystem. The cultural values of coastal people and how they depend on the sea are at risk. However, the increased need for utility and transportation also cause tension, due to global warming. Environmental policies that do not protect the coastal ecosystems and ethical choices on easier utility methods greatly impact the sea star population issue. The only noted work done is more generally towards more general coastal ecosystems such as cleaning and data reports. Since there is very little data gathered specifically on sea star populations, we hope to create a resource that will enable others interested in the topic to learn more. As a team that lives on the west coast, we all are interested in our environment and picked a unique animal to represent such.
Seastar populations have been unexplainably dwindling over time, what other well-known ocean ecosystem issues show correlation?
The problem of a dwindling sea star population matters due to its hardiness as a species. If a population such as the sea star is declining, there could be other populations within the ocean ecosystem being affected unknowingly as well.
###### Research Questions
* Are the rising water temperatures along the Western Coast of the United States having an impact on the Sea Star population?
* With recent numbers in Sea Star population dwindling, how will the shallow ecosystems be affected and how much will that change the ocean?
* How does the population of the other animals in the ecosystem appear to affect the sea star population?
* Comparing the global warming temperatures to the general ecosystem where sea stars reside, is there a noticeable trend?
* What correlation is found between the sea level and heat maps from the following datasets?
* When comparing sea level and the ocean's ecosystem populations, is there a noticeable trend?
###### Visualization Approach 
Our approach to our visualization of each research question falls into two categories. A map style, being a map on the right, with our nav bar on the left, and our description on the bottom right. We believe that having a map on the right rather than covering the entire middle will present users with easily accessible information. The map style is applied to questions one and two. The graph and bar chart style presents the graphic in the top middle of the page, with a navbar on the left and a description on the right. We believe that having a more static visual, such as a graph or bar chart, should be the focus for users as they read through the presented information. Questions three, four, five, and six use the graph and bar chart style format.
###### Shiny Approach
We set up our shiny application by having our UI at the top and our server at the bottom. As a group, this made it easier for us to edit the site without having to constantly find our place within our code. We used read.csv for all our data sets within our project since we were mainly loading excel datasets. The major libraries we used were onlinelibrary, tuvalabs, and epa.gov for all our datasets. Our group organized our code within one program file, app.r is the main file for all of our code. However, if we were to source programs in the future, we would use a separate folder and title it “code”. For other general directories, we used the folder docs for all datasets and rsconnect for our shiny site.
Our sea star population project is unique in the fact that its gathering data that is vaguely scattered. However, due to this same statement, it is very hard to answer more in-depth questions with facts and data. Working with groups needs different roles fulfilled for specifics tasks such as coding, writing, and even debugging. Working with the group has made us all value each other’s roles on a deeper level, leading us to trust one another while completing the project. Within data analysis, we can use the skills we have gained from this project to organize proposals on interesting questions not fully answered currently on the web.
###### Acknowledgements
Our group acknowledges Saurav and Jeeyoung for their help on our shiny application issues.

###### REFERENCES
* [Ochre Sea Star Population](https://tuvalabs.com/datasets/ochre_sea_star_populations/activities) |
* [Sea Stars Distribution](https://onlinelibrary.wiley.com/doi/pdf/10.1111/ddi.12490) |
* [Ocean Heat](https://www.epa.gov/climate-indicators/climate-change-indicators-ocean-heat) |
* [Sea Surface Temperatures](https://www.epa.gov/climate-indicators/climate-change-indicators-sea-surface-temperature) |
* [Sea Level](https://www.epa.gov/climate-indicators/climate-change-indicators-sea-level)
* [Large Scale Impacts](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0192870)

####### **Data set 1:**
The Ochre Sea Star Population data set was created by a Tuva Staff member named Ms.Schauffler. However, the actual project was created by students who participated in a program for the California LIMPETS network. The data set was created for a better understanding of long-term effects on ocean ecosystem life from human interaction. The observation viewed was the recorded data from schools that patrolled the California coast following trends of pop size and location. The data set is a medium amount of collected information that reaches up to four hundred rows with four columns. The following envisioning cards: Stakeholders, Generational Ripple, and Stages of Life we found were the most relevant to this data set. For stakeholders, cultural and utility values within human society are impacting the sea star ecosystem due to global warming. Generational Ripple is observed in both humans and the sea star population making survival and utility decisions that affect one another’s population over time. Finally, Stages of Life, is a relevant card due to its explanation of generational differences over decades of time. The decades of time observed and recorded in this dataset are a clear application of the concept. For variables please refer to Appendix 1 (a) in the “variable name” column.

####### **Data set 2:**
The Sea Level dataset was created by a staff member at the EPA. The dataset was a subset created for a long term understanding of climate change indicators in ocean temperature. The observation viewed the consistent rise in sea level temperatures from 1880 to 2015. The data set is moderately large with five hundred rows and four columns. The following envisioning cards: Generational Ripple, Key Values at Stake, and Value tensions we felt as a group applied the most relevantly to this dataset. Generational Ripple observed the human effect on sea temperature over the course of two hundred years. This proved that a long-term effect over a myriad of time can and will have consequences even if ignored. Key Values at Stake explain the understanding of utility and our daily lives vs the world around us and what is sacrificed in the process. When ignoring the issue of polluting an ecosystem on a large scale for so long, consequences will affect the utility options we choose. Finally, Value Tensions is a card that accurately describes the issues at stake when considering climate change. Societies' values on our utility systems are so essential that we choose to ignore or even deny the issues that are occurring because of such. For variables please refer to Appendix 1 (b) in the “variable name” column.
###### Appendix 1
# ![Ochre Sea Star Population Data Set](https://github.com/zarens131/Group-AA-03/blob/master/images/data1.png)
*figure a*
# ![Sea Level Distribution Data Set](https://github.com/zarens131/Group-AA-03/blob/master/images/data2.png)
*figure b*
###### Appendix 2
*(Due to our like-minded interactions while discussing the following data sets, we have opted for a larger summary of our reflection.)*
As a group, we found communication throughout the project both frustrating and rewarding when finding success. As discussed in the lectures, group management and starting early is essential to a successful project. As we did such, we experienced woes before worrying about timeframes and role completion. This led us to value preparation and respect for the project, ourselves, and proper management of time. More clear and concise roles from the beginning would be an approach we would take much differently next time as a group. While we understood what our roles entailed, there became conflicts and responsibility issues within certain tasks.
###### Appendix 3
We used the envisioning cards to understand how to explain datasets on a comprehensive level. Using them as a dictionary, we were able to conclude our statements properly from the data. While not entirely practical in applying during the actual creation of the project, they are used as a good tool for reflection.
