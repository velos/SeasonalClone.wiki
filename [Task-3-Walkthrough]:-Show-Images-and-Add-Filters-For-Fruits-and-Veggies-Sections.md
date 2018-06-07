**Detailed Walkthrough**. Only consult this page if you are having difficulty completing the task or wish to check your work.

## 1. We want to show images for the produce! Add image property to ProduceItem if you haven't already.

```kotlin
data class ProduceItem(
	//...
	@SerializedName("imgURL") val imgURL: String
	//...
)
```

### Use Glide to populate your ImageViews. Make sure to add INTERNET permission to your Manifest!

### Add Glide to build.gradle:

```kotlin
//Glide for images
implementation 'com.github.bumptech.glide:glide:4.4.0'
```

### Add INTERNET permission to Manifest:

`<uses-permission android:name="android.permission.INTERNET" />`

## 2. Group produce types “Herb”, “Legume”, “Nut”, and “Vegetable" all under Veggies section, and “Fruit” type into the Fruits section. The section headers should be “Fruits” and “Veggies”

Create a custom HeaderItemView and corresponding item_header.xml layout for the section headers.

```kotlin
internal class HeaderItemView @JvmOverloads constructor(
        context: Context,
        attrs: AttributeSet? = null,
        @AttrRes defStyleAttr: Int = 0,
        @StyleRes defStyleRes: Int = 0
) : LinearLayout(context, attrs, defStyleAttr, defStyleRes) {

    private val headerText: TextView by bindView(R.id.tvHeader)

    companion object {
        fun inflate(parent: ViewGroup): HeaderItemView = parent.context.inflate(
                R.layout.item_header, parent, false) as HeaderItemView
    }

    var header: String? = null
        set(value) {
            field = value
            headerText.text = value

        }
}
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
            sortedProduce.add( "Fruits")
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


    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecyclerView.ViewHolder {

        return when (viewType) {
            VIEW_TYPE_ITEM -> {
                val view = BrowseItemView.inflate(parent)
                SimpleViewHolder(view)
            }
            else -> {
                val headerView = HeaderItemView.inflate(parent)
                SimpleViewHolder(headerView)
            }
        }


    }


    override fun onBindViewHolder(holder: RecyclerView.ViewHolder, position: Int) {
        when (holder.itemViewType) {
            VIEW_TYPE_ITEM -> {
                val itemHolder = holder as SimpleViewHolder<BrowseItemView>
                itemHolder.view.produce = itemsWithHeaders[position] as ProduceItem
            }
            VIEW_TYPE_HEADER -> {
                val headerHolder = holder as SimpleViewHolder<HeaderItemView>
                headerHolder.view.header = itemsWithHeaders[position].toString()
            }

        }
    }

    override fun getItemCount(): Int = itemsWithHeaders.size


}
```

## 3. Oh no! Some puppy images got mixed into the produce images. Use a filter to only show items with display = true value in metadata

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


## *Bonus: Use a viewpager to show fruits in one tab, and veggies in another tab.
## **Bonus: Show items that are “new” this month as a separate section.

