## GET endpoints:

* Scrape article from URL and predict tonality
    * URL: `<hostUrl>/scrape-article-and-predict-tonality`
    * Request body example:
    ``` json
    {
    "requestForScrappingService": "https://www.nytimes.com/2023/05/07/world/europe/netherlands-ajax-antisemitism.html",
    "requestForDataAnalysisService": ""
    }
    ```
    * Response body example:
    
    ``` json
    {
    "response": "{\"probabilities\":{\"negative\":0.5765023827552795,\"neutral\":0.40425390005111694,\"positive\":0.019243676215410233}}"
    }
    ```
* Scrape some article from URL and predict political leaning
    * URL: `<hostUrl>/scrape-article-and-predict-leaning`
    * Request body example:
    ``` json
    {
    "requestForScrappingService": "https://www.nytimes.com/2023/05/07/world/europe/netherlands-ajax-antisemitism.html",
    "requestForDataAnalysisService": ""
    }
    ```
    * Response body example:
    
    ``` json
    {
    "response": "{\"probabilities\":{\"left\":0.01003539189696312,\"center\":0.9869439601898193,\"right\":0.00302056223154068}}"
    }
    ```

* Scrape some article from URL and get word cloud for it
    * URL: `<hostUrl>/scrape-article-and-get-wordcloud`
    * Request body example:
    ``` json
    {
    "requestForScrappingService": "https://www.nytimes.com/2023/05/07/world/europe/netherlands-ajax-antisemitism.html",
    "requestForDataAnalysisService": ""
    }
    ```
    * Response body example:
    
    ``` json
    {
    "response": "{\"b64Img\":\"iVBORw0KGgoAAeaVyEzzCwpORfjh2jOhTCoWmMJmb6NM0HFKGjCgNDDTGaOo5AQ1VmtrsIoeE0Vkz7TNdK0DU7mJZScmT0HC2RbvIdQdJWFlNa9CZGWOgvI89xydBWEQJd0XBrDtyag6SZoTs+jOWyMKVFg9+u5kfNJJWeAgK6m5AxOxdG17Q5ezFZUpJKZqe9J3pHJjggg==... shortened for the example\"}"
    }
    ```

* Call scraping service
    * URL: `<hostUrl>/call-scraping-service`
    * Request body example:
    ``` json
    {
    "requestForScrappingService": "https://www.nytimes.com/2023/05/07/world/europe/netherlands-ajax-antisemitism.html",
    "requestForDataAnalysisService": ""
    }
    ```
    * Response body example:
    
    ``` json
    {
    "response": "Article{content='Advertisement Continue reading the main story Supported by Continue reading the main story Dutch Police Arrest 154 Soccer Fans Over Antisemitic Chants Though the Netherlands’ Jewish population is tiny, Jewish identity — and antisemitic abuse — has become entangled in the country’s soccer culture. Send any friend a story As a subscriber, you have 10 gift articles to give each month. Anyone can read what you share. Give this article AZ players celebrating with supporters after a match between AZ Alkmaar and Ajax in September.Credit...Olaf Kraak/EPA, via Shutterstock By Claire Moses Reporting from Amsterdam May 7, 2023 The police in Amsterdam arrested 154 soccer fans for singing antisemitic chants on the train while on the way to a match on Saturday, the authorities said, the latest in a series of bigoted public displays in the country. The police said that the supporters continued the songs and chants even after being told to stop, and then were arrested on charges that included insulting a group of people because of their race, religion or conviction. Those arrested were supporters of AZ Alkmaar, a team from a town about a 40-minute drive northwest of Amsterdam, the capital. They were going to see their team play Ajax, a club with roots in a historically Jewish area of the city. “Violence, insults and other criminal acts aren’t accepted,” the police said in a statement, adding that 11 fans had spent the night in jail on suspicion of destroying windows and violence toward officers. This is far from the first case of antisemitism in Dutch soccer, particularly directed at the Amsterdam team. “It’s a stubborn problem,” said Naomi Mestrum, the director of the Center for Information and Documentation Israel (CIDI), a Dutch organization that combats antisemitism. What was different about this incident, she said, was that the police had acted in the moment and made immediate arrests. “Usually we press charges afterward,” she said. CIDI filed a case in April against someone who the organization said made antisemitic remarks through a microphone outside the soccer stadium in Rotterdam. Prosecutors are investigating, the Dutch media reported. AZ Alkmaar, the soccer club whose fans were arrested on Saturday, denounced the chants. “The club strongly condemns inflammatory behavior and discrimination and emphatically distances itself from those who made themselves guilty of it,” the team said in a statement. Though Ajax doesn’t currently have Jewish players, and it was not founded as a Jewish club, emblems of Jewish identity have long been associated with the Amsterdam team, which has had some notable Jewish players and officials. Israeli flags are often seen during matches, and are also for sale outside the stadium. Die-hard fans — even those who aren’t Jewish — wear Star of David necklaces in support of the club. It’s time for that to end, said Ms. Mestrum. “Ajax doesn’t have anything to do with Jews anymore,” she said. But, she added, soccer rivalries and the abuse that goes with them have had an effect on how Jewish people are perceived in society. “People’s awareness continues to decline,” Ms. Mestrum said. “I’m especially worried about a lack of historical awareness and the seriousness of antisemitism.” Saturday’s arrests came two days after the Netherlands’ national day of remembrance, which commemorates Dutch victims of war, including those who were killed during the Holocaust and World War II as a whole. “On May 4, we remember the victims of war, including 102,000 fellow citizens who were deported to gas chambers,” Ms. Mestrum said. These chants “show a total lack of awareness by the fans.” In December 2022, the Dutch government announced a plan to combat antisemitism in the Netherlands to show that the country takes the problem seriously. Antisemitic incidents are on the rise in the Netherlands, said Ms. Mestrum, whose organization logged 183 cases excluding online abuse in 2021, a 36 percent increase compared to the year before. The country has roughly 30,000 Jewish people, according to the World Jewish Congress, out of a population of 17 million, with the community concentrated in Amsterdam. In the United States, the number of antisemitic incidents in 2022 was the highest since the Anti-Defamation League began keeping track in 1979, the Jewish advocacy group said. Even outside soccer, racist and antisemitic slogans have become a growing problem in the Netherlands. Over New Year’s, white supremacist phrases — including “happy white 2023” — were projected on a bridge in Rotterdam. In February, antisemitic phrases based on a conspiracy theory were projected onto the Anne Frank House in Amsterdam. Claire Moses is a writer for The Morning based in London. Before joining The Times in 2017, she worked at BuzzFeed News and other news outlets. She is originally from the Netherlands. @clairemoses A version of this article appears in print on , Section A, Page 4 of the New York edition with the headline: Dutch Police Arrest 154 Soccer Fans Singing Antisemitic Songs and Chants Before a Match. Order Reprints | Today’s Paper | Subscribe Give this article Advertisement Continue reading the main story\n', title='Dutch Police Arrest 154 Soccer Fans Over Antisemitic Chants - The New York Times', url='https://www.nytimes.com/2023/05/07/world/europe/netherlands-ajax-antisemitism.html', publication='', author='', date='2023-05-07T12:19:58-04:00'}"
    }
    ```

* Predict tonality for a given article
    * URL: `<hostUrl>/predict-tonality`
    * Request body example:
    ``` json
    {
    "requestForScrappingService": "",
    "requestForDataAnalysisService": "An example sentence."
    }
    ```
    * Response body example:
    
    ``` json
    {
    "response": "{\"probabilities\":{\"negative\":0.21574190258979797,\"neutral\":0.715382993221283,\"positive\":0.06887507438659668}}"
    }
    ```
* Predict political leaning for a given article
    * URL: `<hostUrl>/predict-leaning`
    * Request body example:
    ``` json
    {
    "requestForScrappingService": "",
    "requestForDataAnalysisService": "An example sentence."
    }
    ```
    * Response body example:
    
    ``` json
    {
    "response": "{\"probabilities\":{\"left\":0.33694183826446533,\"center\":0.2496802657842636,\"right\":0.41337794065475464}}"
    }
    ```
* Get word cloud for a given article
    * URL: `<hostUrl>/wordcloud`
    * Request body example:
    ``` json
    {
    "requestForScrappingService": "",
    "requestForDataAnalysisService": "An example sentence."
    }
    ```
    * Response body example:
    
    ``` json
    {
    "response": "{\"b64Img\":\"iVBORw0KGgoAAAANSUhEUgAAAyAAAAMgCAYAAADbcAZoAAAAOXRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjcuMSwgaHR0cHM6Ly9tYXRwbG90bGliLm9yZy/bCgiHAAAACXBIWXMAAA9hAAAPYQGoP6dpAAEAAElEQVR4nOzddN... shortedned for the example"
    }
    ```

## How to run the backend
* Install Java 17
  * environment variable setup:
    * PATH: must contain <your_JDK_installation_dir>/bin
    * JAVA_HOME: set to <your_JDK_installation_dir>
* Install maven
  * environment variable setup:
    * PATH: must contain <your_Maven_installation_dir>/bin
    * (for Windows) M2_HOME: set to <your_Maven_installation_dir>
    * (for Windows) MAVEN_HOME: set to <your_Maven_installation_dir>
* Clone repo
* Navigate to repo_root\backend
* run `mvn spring-boot:run`

