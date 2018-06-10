**Detailed Walkthrough**. Only consult this page if you are having difficulty completing the task or wish to check your work.

## 1. We want to show images for the produce! 

Add an ImageView to the item_produce.xml layout.

Add image property to ProduceItem if you haven't already.

```kotlin
data class ProduceItem(
	//...
	@SerializedName("imgURL") val imgURL: String
	//...
)
```

Use Glide to populate your ImageViews. Make sure to add INTERNET permission to your Manifest!

Add Glide to build.gradle:

```kotlin
//Glide for images
implementation 'com.github.bumptech.glide:glide:4.4.0'
```

Add INTERNET permission to Manifest:

`<uses-permission android:name="android.permission.INTERNET" />`


If everything went well, you should see a list of produce items with images!

![task3_complete](http://i66.tinypic.com/wvrbir.png)



## 2. Group produce types “Herb”, “Legume”, “Nut”, and “Vegetable" all under Veggies section, and “Fruit” type into the Fruits section. The section headers should be “Fruits” and “Veggies”

Create an item_header.xml layout for the section headers.
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/browseItemView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:background="@android:color/white">

    <TextView
        android:id="@+id/tvHeader"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="16dp"
        android:layout_marginStart="16dp"
        android:layout_marginTop="24dp"
        android:letterSpacing="0.03"
        android:textColor="@android:color/black"
        android:textSize="20sp" />

</RelativeLayout>
```
## 3. Modify your adapter to use getItemViewType and create a heterogeneous layout with Veggies section and Fruits section

```kotlin
class SeasonalAdapter(private val items: List<ProduceItem>) : RecyclerView.Adapter<RecyclerView.ViewHolder>() {

    val FRUIT_TYPE = "Fruit"
    val VEGETABLE_TYPE = "Vegetable"
    val HERB_TYPE = "Herb"
    val LEGUME_TYPE = "Legume"
    val NUT_TYPE = "Nut"

    private val itemsWithHeaders = sortItemsByHeader(items)

    init {
        notifyDataSetChanged()
    }

    private fun sortItemsByHeader(items: List<ProduceItem>): List<Any> {

        val sortedProduce = mutableListOf<Any>()
        if (items.isNotEmpty()) {
            sortedProduce.add("Fruits")
            sortedProduce.addAll(items.filter { item -> item.type == FRUIT_TYPE })
            sortedProduce.add("Veggies")
            sortedProduce.addAll(items.filter { item ->
                listOf(VEGETABLE_TYPE, HERB_TYPE, LEGUME_TYPE, NUT_TYPE).contains(item.type)
            })
        }

        return sortedProduce

    }

    companion object {
        private const val VIEW_TYPE_HEADER = 0
        private const val VIEW_TYPE_ITEM = 1
    }

    override fun getItemViewType(position: Int): Int {
        if (itemsWithHeaders[position] is ProduceItem) {
            return VIEW_TYPE_ITEM
        }
        return VIEW_TYPE_HEADER
    }


    inner class HeaderViewHolder(view: View) : RecyclerView.ViewHolder(view) {
        val headerLabel: TextView by bindView(R.id.tvHeader)
    }

    inner class BrowseItemViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {

        val name: TextView by bindView(R.id.tvName)
        val type: TextView by bindView(R.id.tvType)
        val img: ImageView by bindView(R.id.ivProduce)

    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecyclerView.ViewHolder {

        return when (viewType) {
            VIEW_TYPE_ITEM -> {
                val v = parent.context.inflate(R.layout.item_produce, parent, false)
                BrowseItemViewHolder(v)
            }
            else -> {
                val v = parent.context.inflate(R.layout.item_header, parent, false)
                HeaderViewHolder(v)
            }
        }
    }

    override fun onBindViewHolder(holder: RecyclerView.ViewHolder, position: Int) {
        when (holder.itemViewType) {
            VIEW_TYPE_ITEM -> {
                val itemHolder = holder as BrowseItemViewHolder
                val item = itemsWithHeaders[position] as ProduceItem
                itemHolder.name.text = item.name
                itemHolder.type.text = item.type

                Glide.with(holder.itemView)
                        .load(item.imgURL)
                        .into(itemHolder.img)

            }
            VIEW_TYPE_HEADER -> {
                val headerViewHolder = holder as HeaderViewHolder
                val sectionTitle = itemsWithHeaders[position] as String
                headerViewHolder.headerLabel.text = sectionTitle
            }

        }
    }

    override fun getItemCount(): Int = itemsWithHeaders.size
}
```

## 4. Oh no! Some puppy images got mixed into the produce images. Use a filter to only show items with display = true value in metadata

Add display property to ProduceItem if you haven't already.

```kotlin
data class ProduceItem(
	//...
	@SerializedName("Display") val display: Boolean
	//...
)
```

Just change your sortItemsByHeader method to use a filter for display = true

```kotlin
val displayItems = items.filter { item -> item.display }
val sortedProduce = mutableListOf<Any>()
if (displayItems.isNotEmpty()) {
    sortedProduce.add( "Fruits")
    sortedProduce.addAll(displayItems.filter { displayItem -> displayItem.type == FRUIT_TYPE })
    sortedProduce.add("Veggies")
    sortedProduce.addAll(displayItems.filter { displayItem ->
        listOf(VEGETABLE_TYPE, HERB_TYPE, LEGUME_TYPE, NUT_TYPE).contains(displayItem.type)
    })
}
```

Here's an example of what it should look like at the end:

![task1_complete2](http://i67.tinypic.com/ix7gop.png)  ![task4_complete1](http://i63.tinypic.com/5loxex.png) 

#### *Bonus: Show items that are “new” this month as a separate section. Then, use month picker to dynamically load what's new this month based on the month selected. 

***

### You can checkout the solution branch at solutions/task3-sectionFilter