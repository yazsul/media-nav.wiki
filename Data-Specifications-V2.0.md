# **The data specification needed for the data analysis services:**

## API Specification

### POST endpoints:
* Tonality prediction:
    * URL: `<hostUrl>/predict_tonality`
    * Request body example:
    ``` json
    {
        "text": "An example sentence."
    }
    ```
    * Response body example:
    ``` json
    {
        "probabilities": {
            "negative": 0.21574221551418304,
            "neutral": 0.7153827548027039,
            "positive": 0.0688750147819519
        }
    }
    ```
* Political leaning prediction:
    * URL: `<hostUrl>/predict_leaning`
    * Request body example:
    ``` json
    {
        "text": "An example sentence."
    }
    ```
    * Response body example:
    ``` json
    {
        "probabilities": {
            "left": 0.3369416892528534,
            "center": 0.24968023598194122,
            "right": 0.4133780598640442
        }
    }
    ```
* Wordcloud creation:
    * URL: `<hostUrl>/wordcloud`
    * Request body example:
    ``` json
    {
        "text": "It seems like black cherry and full-bodied are the most mentioned characteristics, and Cabernet Sauvignon is the most popular of them all. This aligns with the fact that Cabernet Sauvignon \"is one of the world's most widely recognized red wine grape varieties. It is grown in nearly every major wine-producing country among a diverse spectrum of climates from Canada's Okanagan Valley to Lebanon's Beqaa Valley"
    }
    ```
    * Response body example:
    ``` json
    {
        "b64Img": "<png_base64_representation>"
    }
    ```