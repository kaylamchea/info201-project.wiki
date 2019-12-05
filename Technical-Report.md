# Education Around the World 

**Project**: Demonstrating education inequality among youth across the world.

**Team Members**: 
* Kayla Chea
* Kevin Chou
* Yanpei Xu
* Sinan Zhao  

Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019  

## 1.0 Introduction
**1.1 Problem Situation.**  
Our problem is the high levels of education inequality that occur across countries, particularly developed countries vs. developing countries, and between groups within countries (socioeconomic, gender, etc). The direct stakeholders of our problem are the youth not receiving a basic education and the teachers who may not have the proper resources to teach students. Some indirect stakeholders are the citizens and the countries as a whole. Countries that lack educated youth may suffer in terms of social and economic development. 

The value tension in play for societies is educating more children supports inclusive education but reduces funding for other non-education departments. The value tension in play for individual families is a child receiving an education supports inclusive education but reduces the financial support for the child's family as the child can no longer help with work. One political element that bears on this problem is that some governments may not have policies for free education because they don't have enough money to support it. It could be considered unethical to not provide basic education for all youth though. 

In terms of work done in this area, the World Inequality Database on Education has collected a lot of data on education across the world. UNICEF has also done a lot to provide learning opportunities to children globally. We are building on this work by bringing awareness to this education inequality through our visualizations. We are motivated to work on this because we believe we believe it is an important problem more people should be aware of. 

**1.2 What is the problem?**  
The problem is the vast difference in educational opportunities for youth across countries. The education a child receives is greatly influenced by factors they have little control over such as their location, gender, or wealth. Some youth are receiving 12 years of education for free while others aren't even able to attend primary school. This is an issue because primary school and secondary school prepare youth for the rest of the world and are vital to their development but many aren't attending them.

**1.3 Why does it matter?**  
This problem matters because a basic education could be considered a human right of every child. This problem also matters because it not only impacts the future of the youth but also the country as a whole. A good education is vital to succeeding in this world so the economies of countries with few educated youths may suffer. This creates a negative feedback loop where countries with many educated youths grow richer and can provide a better education while countries with few educated youths grow poorer and have less funding for education. 

**1.4 How will it be addressed?**  
We plan to address this problem by creating visualizations that demonstrate the drastic difference in the number of children receiving an education across various countries. We organized the data by country and by region and visualized the data using a bar graph, line graphs, and a world map. In general, the audience of our work is normal citizens. We want society as a whole to gain more awareness of this ongoing problem, which hopefully sparks more demands for change. 

## 2.0 Research Questions
* How does average years of primary schooling attained differ across the countries in a region?
* How has the percent of no schooling attained in the population changed over the years for each region?
* How does average years of total schooling attained differ across the world?

## 3.0 Data Set
### "Educational Attainment for Population Aged 15 and Over - Total Population"
This [data set](https://github.com/kaylamchea/info201-project/blob/master/data/barro_lee_dataset.csv) was created by Robert J. Barro, Professor of Economics at Harvard, and Jong-Wha Lee, Professor of Economics at Korea University. It provides educational attainment estimates for the total population of 146 countries from 1950 to 2010 in 5-year increments. It was created so that others can use the data to measure the impact of educational attainment on social and economic outcomes. This data set was accessed from the [Barro-Lee website](http://www.barrolee.com/).

An observation is represented by a country and a specific year (e.g. 1950, 1955, 1960, etc.). Each observation has the country's name, population, region code, Barro-Lee country code, and World Bank country code, the percentage of the population who attained primary schooling, secondary schooling, and tertiary schooling, the percentage of the population who completed primary school, secondary school, and tertiary school, and average years of total schooling, primary schooling, secondary schooling, and tertiary schooling (see Appendix 1). Each observation also has the sex, starting age, and ending age being considered. These values are determined by what subset of the data is downloaded. From the website you can download the data as educational attainment by 5-year age group, for population aged 15+, and/or for population aged 25+. For each of those, you can download the data for the total population, female population, or male population.

Our data set contains 1898 observations. As described above, our data set is a subset of a larger data set. It was created by averaging the data of the 5-year age groups and summing the data of the female population and male population. 

One strength of the data set is that it covers data over a wide range of countries and years. It serves as documentation for educational attainment in the past and present as the data set is ongoing. This data may be useful for future generations if they want to show the prominence of education inequality or show how education has changed. One weakness of this data set is the data are estimates based on various census/survey observations so they may be slightly inaccurate. Another weakness of this data set is that it could be used in non-intended ways. People may leave out certain observations of the data set to support their agenda (e.g. using data from 1950 to exaggerate education inequality). 

In terms of data wrangling, we didn't have to reshape or clean our data. We worked with the data set in its original form. There are also no missing values from the data set as the numbers are estimates.  

## 4.0 Information Visualizations
To answer our first research question, we created a bar graph that allows you to compare the average years of primary schooling attained across the countries in one region. We also decided to rotate the graph so that the country names would be easier to read. 

To answer our second research question, we created a visualization that allows you to select one or more regions and look at and/or compare how the percentage of no schooling attained in each region changed over the years. 

To answer our third research question, we created a choropleth world map that shows each country's average years of schooling using a color scale. This map allows users to easily identify which countries had more schooling (lighter shades) and which had less schooling (darker shades) overall.

## 5.0 Shiny Application
Our Shiny application has 6 pages, a background page, 3 pages of information visualizations, a conclusion page, a page to discuss the tech we used and an about us page.

We loaded our data using a .csv file contained in a data directory. The major libraries we used are shiny, dplyr, ggmap, ggplot2, gridExtra, and plotly. All of our code is contained in app.R, our Shiny application. 

## 6.0 Conclusion
One strength of our project is the fact that we are addressing and shedding light on an actual ongoing issue in the world.  Another strength of our project is our visualizations, particularly the second and third ones, allow easy comparison of schooling across the world. Users can look at all the data in one place so it's easy to compare the values across countries. 

One weakness of our project is our data set. Our data set consists of estimates and our age group is from 15 and above so our data may be slightly inaccurate and/or skewed. Another weakness of our project is the fact that we show education inequality exists but don't show how a lack of education impacts a country.

The main lesson we learned from this project is how to collaborate with others and organize and format data to draw insights.

In the future, someone could work on figuring out how a lack of education impacts a country or if there are any characteristics of a country that correlate to less schooling.

## References
Barro, Robert and Jong-Wha Lee, 2013, "A New Data Set of Educational Attainment in the World, 1950-2010." Journal of Development Economics, vol 104, pp.184-198.

## Appendix 1: Data Dictionary
| Variable Name | Description | Data Type | Measurement Type |
| - | - | - | - |
| BLcode | Barro-Lee Country Code | Numeric | Ratio |
| country | Country Name | Character | Nominal |
| year | Year | Numeric | Interval |
| sex | Sex | Character | Nominal |
| agefrom | Starting Age | Numeric | Ratio |
| ageto   | Finishing Age | Numeric | Ratio |
| lu | Percentage of No Schooling Attained in Population | Numeric | Ratio |
| lp | Percentage of Primary Schooling Attained in Population | Numeric | Ratio |
| lpc | Percentage of Complete Primary Schooling Attained in Population | Numeric | Ratio |
| ls | Percentage of Secondary Schooling Attained in Population | Numeric | Ratio |
| lsc | Percentage of Complete Secondary Schooling Attained in Population | Numeric | Ratio |       
| lh | Percentage of Tertiary Schooling Attained in Population | Numeric | Ratio |
| lhc | Percentage of Complete Tertiary Schooling Attained in Population | Numeric | Ratio |
| yr_sch | Average Years of Schooling Attained | Numeric | Ratio |
| yr_sch_pr | Average Years of Primary Schooling Attained | Numeric | Ratio |
| yr_sch_se | Average Years of Secondary Schooling Attained | Numeric | Ratio |
| yr_sch_ter | Average Years of Tertiary Schooling Attained | Numeric | Ratio |
| pop | Population | Numeric | Ratio |
| WBcode | World Bank Country Code | Character | Nominal |
| region_code | Region Code | Character | Nominal |

## Appendix 2: Reflections
* **Kayla Chea**: This project has taught me a lot about education inequality and how prevalent it still is in the world. This project also taught me a lot about Shiny and creating data visualizations with ggplot and plotly. The entire process of working on this project was fairly frustrating due to my lack of knowledge of Shiny and R and the lack of guidance from the class. I spend the majority of my time Googling how to implement something rather than coding. It was satisfying when I got my data visualizations to work though. Something I would do differently in the future is work on the project consistently because cramming is stressful. I would also comment as I go so that my code is more readable for my teammates and I. This project has reinforced the idea that I prefer being a thinker/innovator over a coder. I liked learning about the problem but not coding the visualizations. 
* **Kevin Chou**: The largest thing that I took away from this project was that creating powerful and stunning visualizations with R and Shiny is actually a lot easier than you would expect. Coming into this project, I was extremely nervous about how difficult the coding portion was going to be. The task seemed extremely daunting by itself (we literally learned what R was 10 weeks ago??). On top of that, we were expected to collaborate with three other complete strangers. However, my fears were instantly quenched when I first met my team and began working on the project. It was difficult but fulfilling and fun at the same time! Through this project, I think I really gained a lot of experience utilizing the ggplot2 and dplyr packages. I was in charge of creating a visualization that clearly displayed the percentage of kids not in school around the world. Since our original data frame was so large, this task required a lot of filtration and piping. After using dplyr so much, I now understand the basic logic behind dplyr and can visualize how my function calls physically transform the data frame. I then had to actually create the visual. It surprised me how easily I caught onto ggplot2 - the syntax was actually very, very intuitive. I do not think that I would do anything differently if I had to redo this project with another group. This project helped me develop my identity as both a coder and an innovator. I learned vital skills about collaborating with a group in order to complete a coding project and the importance of not being afraid to throw out new ideas. I am proud of what our group accomplished with our knowledge of R and it amazes me how powerful the application we created is.
* **Yanpei Xu**: In this project, I learned that the educational inequality across the world and how the values are differing from region to region. I also learned how to use ggplot2 and plotly to make visualizations about my research so it can provide a clear interpretation for the audience to have a better understanding. Getting the database and coding part for this project was frustrating because It was hard for me to filter out the information I want to do research on. Since this is my first experience learning the R language or coding in general, I am delighted with my visualizations and outcomes. In the future, as I am going to keep learning coding skills and other coding languages, I will be more familiar with data wrangling, functions, and comments. I also want to be more efficient when writing my code and put useful information into a precise formation. Also, add comments so others can understand my system quickly. This project helped me develop my identity both as a coder, thinker and innovator. The innovation of our data is relatively extraordinary, and now I understand how technological advancement and data science can lead to an impact on human beings.
* **Sinan Zhao**: This project makes me realize how serious education inequality is across the world through the process of collecting data online and wrangling and formatting databases. It also helps me find out that how powerful interactive data visualizations can be to connect users and coders and represent complicated information by rendering simple dynamic plots. It reinforces my skill of utilizing ggplot2, dyplr, data frame, shiny and more importantly, is helps me integrates all these skills. Only using ggplot2 or dyplr in homework can be easy, but building a complete html website with appropriate layout and interactive visualizations requires coders to develop a whole rigorous thinking of programming. Practice is always harder than reading textbooks and listening to the lecture, and that’s why we got stuck often when doing the project. This urged us to find answers, to read textbooks, to search resources online and learn how to debug step by step. I also learn how to collaborate with my teammates. It develops my ability to understand others’ thoughts by reading their codes and also make me reflect if my codes are readable enough to cost others little time to understand. And I believe this realization is the most important thing in the team work of programming. Overall, this project gives me the experience I’ve never had in other programming classes and I believe it provides a solid foundation of my future learning of programming.

## Appendix 3: Use of Envisioning Cards
We used the envisioning cards to figure out our direct and indirect stakeholders, the value tensions of our problem, and the political, social, and ethical elements of our problem. We also used the cards to brainstorm some of the strengths and weaknesses of our data set.

