## 1. Add both files (seasonal_metadata.json and seasonal_california.json) to assets directory

 seasonal_metadata.json: https://drive.google.com/file/d/1w5BQOje4-Hqk586gG5OWDH0O_LfPtnFo/view?usp=sharing

 seasonal_california.json: https://drive.google.com/open?id=1D0NgqCuaQAr0ilATxE7uulXtgn0rSMVb

## 2. Use Google gson (github.com/google/gson) to build.gradle.

```kotlin
// https://github.com/google/gson
implementation 'com.google.code.gson:gson:2.8.2'
```
 
## 3. Fill in your client models to mimic the JSON files. Allow GSON to deserialize your JSON into fields using `@SerializedName` for your client models. 

Your data classes will look similar to this:

```kotlin
data class ProduceItem(
        @SerializedName("ID") val id: String,
        @SerializedName("Name") val name: String,
        @SerializedName("Type") val type: String,
        @SerializedName("Description") val description: String
)
```

```kotlin
data class ProduceByState(
        @SerializedName("ID") val id: String,
        @SerializedName("months") val months: ProduceMonth
)
```

```kotlin
data class ProduceMonth(
        @SerializedName("January") val january: Boolean,
        @SerializedName("February") val february: Boolean,
        @SerializedName("March") val march: Boolean,
        @SerializedName("April") val april: Boolean,
        @SerializedName("May") val may: Boolean,
        @SerializedName("June") val june: Boolean,
        @SerializedName("July") val july: Boolean,
        @SerializedName("August") val august: Boolean,
        @SerializedName("September") val september: Boolean,
        @SerializedName("October") val october: Boolean,
        @SerializedName("November") val november: Boolean,
        @SerializedName("December") val december: Boolean
)
```

## 4. Parse JSON files into a list of ProduceItems. All produce names and descriptions are in seasonal_metadata, and California items are in seasonal_california. You can connect them by id. Hint: try map and filter


Declare the strings for the files:

```kotlin
val SEASONAL_METADATA_JSON = "seasonal_metadata.json"
val SEASONAL_CALIFORNIA_JSON = "seasonal_california.json"
```

Use AssetManager to open file, and parse JSON:

```kotlin
fun getProduceItemsFromJSON(context: Context): List<ProduceItem> {
    val assetManager = context.assets

    val metadataFile = assetManager.open(SEASONAL_METADATA_JSON)
    val metadata = metadataFile.readBytes().toString(Charset.defaultCharset())

    val stateJSONFile = assetManager.open(SEASONAL_CALIFORNIA_JSON)
    val stateJSONString = stateJSONFile.readBytes().toString(Charset.defaultCharset())
    val produceItems = parseJSONFile(metadata, stateJSONString)

    return produceItems
}
```


In order to parse the JSON file, use GSONBuilder:

```kotlin
private fun parseJSONFile(jsonString: String, stateJSONString: String): List<ProduceItem> {

    val gsonBuilder = GsonBuilder().setPrettyPrinting().create()

    //parse seasonal_metadata
    val produceItemList: List<ProduceItem> = gsonBuilder.fromJson(jsonString, object :
            TypeToken<List<ProduceItem>>() {}.type)

    //parse seasonal_california
    val californiaProduceIds: List<ProduceByState> = gsonBuilder.fromJson(stateJSONString, object :
            TypeToken<List<ProduceByState>>() {}.type)


    val juneIds = californiaProduceIds.filter { it -> it.months.june }
            .map { it -> it.id }


    val juneProduce = produceItemList.filter { it -> (juneIds.contains(it.id)) }

    return juneProduce
}
```


## 5. Populate your RecyclerView with ProduceItems in June for California.

In MainActivity’s onCreate(), replace fake data with a call to getProduceItemsFromJSON()

```kotlin
//retrieve data from json files
val items = getProduceItemsFromJSON(this)
```

Run the app, and you should see a list of California produce items with either "Fruit" or "Vegetable" produce type.
![task2_complete](http://i65.tinypic.com/23huezc.png)
 