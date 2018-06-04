**Detailed Walkthrough**. Only consult this page if you are having difficulty completing the task or wish to check your work.

## 1. Replace item_produce with a custom view called BrowseItemView that can be used by RecyclerView/adapter to load data.

```kotlin
internal class BrowseItemView @JvmOverloads constructor(
        context: Context,
        attrs: AttributeSet? = null,
        @AttrRes defStyleAttr: Int = 0,
        @StyleRes defStyleRes: Int = 0
) : LinearLayout(context, attrs, defStyleAttr, defStyleRes), View.OnClickListener {

    private val produceName: TextView by bindView(R.id.tvName)
    private val img: ImageView by bindView(R.id.ivProduce)
    private val produceType: TextView by bindView(R.id.tvType)


    companion object {
        fun inflate(parent: ViewGroup): BrowseItemView = parent.context.inflate(
                R.layout.item_produce, parent, false) as BrowseItemView
    }

    interface OnClickListener {
        fun onClick(v: BrowseItemView)
    }

    override fun onClick(v: View) {
        onClickListener?.onClick(this)
    }

    var onClickListener: OnClickListener? = null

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

## 2. Add image property to ProduceItem if you haven't already.

```kotlin
data class ProduceItem(
	//...
	@SerializedName("imgURL") val imgURL: String
	//...
)
```

## 3. Use Glide to populate your ImageViews. Make sure to add INTERNET permission to your Manifest!

Add Glide to build.gradle:

```kotlin
//Glide for images
implementation 'com.github.bumptech.glide:glide:4.4.0'
```

Add INTERNET permission to Manifest:

`<uses-permission android:name="android.permission.INTERNET" />`

If everything went well, you should see a list of produce items with images!

![task3_complete](http://i66.tinypic.com/wvrbir.png)
