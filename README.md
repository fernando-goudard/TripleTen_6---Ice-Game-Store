# TripleTen_6---Ice-Game-Store


## Integrated Project


The activity consists of analyzing data collected in 2016 from an online store. The online store Ice sells video games worldwide, and the data to be analyzed is historical data on game sales. The goal is to identify potential successes in order to plan an advertising campaign for 2017.


## General Conclusion

First, an initial observation of the dataframe data was made to identify problems that could affect the analysis. The problems found were:

    Need to put column names in lowercase;
    One column had the wrong type;
    Six columns had missing values.

The column names and column type were corrected. The missing values in the critical_score, user_score, and rating columns were not filled in because there were no values in the table linked to them. Thus, it was also not possible to identify the reason for their absence. They were not deleted because these columns will be necessary for the analysis. The other columns with missing values and the rows that contained them were deleted because they represented less than 1% of the dataframe. To improve the analysis, the total_sales column was created.


The analysis identified the following:

    There was an upward trend in game releases each year, peaking in 2008, followed by a downward trend until 2016.

    The lifespan of a platform is approximately 10 years.

    The data used for the analysis will be from 2014 to 2016.

    The platforms leading sales in 2016 are PS4 with 69 million, XOne with 26 million, and 3DS with almost 15 million game sales for the platform. Between 2015 and 2016, all platforms are on a downward trend.

    The platforms have certain games that account for the majority of sales on those platforms.

    User reviews do not affect total game sales. Professional reviews have a positive relationship with total sales.

    The best-selling game from 2014 to 2016 was Call of Duty: Black Ops 3, with most sales on PS4 and XOne. Sales distribution is relative to total sales distribution by platform.

    The most profitable genres are “Shooter,” “Action,” and “Role-Playing.” The main genres are also those with the largest outliers, with these outliers being the best-selling games of the period.

User profiles were created for each region to identify whether there are different trends. The regions are North America, Japan, and Europe. The user profiles for North America and Europe are very similar, with the PS4 console leading the market. In North America, the XOne has sales close to those of the PS4, which is not the case in Europe. The main genres are “Shooter” and “Action,” but the position is reversed in Europe. The profile for Japan is different, with the main console being the 3DS. The main genres are “Role-Playing” and “Action,” and the most common rating is “T.” Japanese users consume RPG games playing on the 3DS console.

Two hypothesis tests were performed on the average ratings of users between platform and genre. The tests showed that the average ratings of Xbox One and PC users are the same and that the average ratings of users for the Action and Sports genres are different.

In conclusion, based on the analysis, a good advertising campaign should focus on the PS4 platform for “Shooter” and ‘Action’ games with an “M” rating in North America and Europe.