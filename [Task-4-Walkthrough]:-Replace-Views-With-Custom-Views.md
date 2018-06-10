**Detailed Walkthrough**. Only consult this page if you are having difficulty completing the task or wish to check your work.

## 1. Create a custom view called BrowseItemView that holds the items from item_produce. This new view can be used by RecyclerView/adapter to load data.

```kotlin
internal class BrowseItemView @JvmOverloads constructor(
        context: Context,
        attrs: AttributeSet? = null,
        @AttrRes defStyleAttr: Int = 0,
        @StyleRes defStyleRes: Int = 0
) : LinearLayout(context, attrs, defStyleAttr, defStyleRes) {

    private val produceName: TextView by bindView(R.id.tvName)
    private val img: ImageView by bindView(R.id.ivProduce)
    private val produceType: TextView by bindView(R.id.tvType)

    companion object {
        fun inflate(parent: ViewGroup): BrowseItemView = parent.context.inflate(
                R.layout.item_produce, parent, false) as BrowseItemView
    }

    override fun onFinishInflate() {
        super.onFinishInflate()
        setOnClickListener(this)
    }

    var produce: ProduceItem? = null

        set(value) {

            field = value
            produceName.text = value?.name
            produceType.text = value?.type

            Glide.with(this)
                    .load(value?.imgURL)
                    .into(img)
        }

}
```

Remember to update `item_produce.xml` to use your new view class!

## 2. Create a custom HeaderItemView for the corresponding item_header.xml layout for the section headers.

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

Again, update the corresponding XML file to reference your new view.

## 3. Modify your adapter to use SimpleViewHolder (from the presentation today) to replace the multiple ViewHolders.

```kotlin
@Suppress("UNCHECKED_CAST")
class SimpleViewHolder<out T : View>(itemView: T) : RecyclerView.ViewHolder(itemView) {
    val view: T
        get() = itemView as T
}
```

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

Here's an example of what it should look like at the end:

![task1_complete2](http://i67.tinypic.com/ix7gop.png)  ![task4_complete1](http://i63.tinypic.com/5loxex.png) 

***

### You can checkout the solution branch at solutions/task4-customview

***
#### *Bonus: Show items that are “new” this month as a separate section. Then, use month picker to dynamically load what's new this month based on the month selected. 

#### **Bonus: Use a viewpager to show fruits in one tab, and veggies in another tab.
