We have a series of tasks for building out SeasonalClone, an Android app to help you get a list of seasonal fruits and veggies in your area (In these tasks, we'll be using California as an example).

Check out https://bit.ly/2J31WqQ to see the original app.

You can refer to the task wikis on the right if necessary, but we recommend trying out each of these tasks on your own first.

# Task 1: Load a RecyclerView with test data

###  1. Create an item_produce.xml layout that shows name and type of produce underneath in the recycler view. Something like this:

![item_produce](http://i63.tinypic.com/oh785c.png)


###  2. Create a data model for ProduceItem with name, type, and description. You will be needing this to populate a list of ProduceItems into the recyclerview.

### 3. Use bindView/Kotterknife for binding views using KotterKnife  at https://github.com/JakeWharton/kotterknife

You can just copy ButterKnife.kt into your project: [ButterKnife.kt](https://github.com/JakeWharton/kotterknife/blob/master/src/main/kotlin/kotterknife/ButterKnife.kt)

In your MainActivity, make sure you use it to bind to the RecyclerView:

#### Use a RecyclerView/adapter for loading data
- Create the adapter for loading a list of ProduceItems.

- We'll need to inflate view in our adapter, and it seems useful to create as an extension function if we'll be reusing it. Try creating an extension function for Context.inflate for the situation where you need to use 
`LayoutInflater.from(this).inflate(resource, root, attachToRoot)` in your adapter.

### 4. Create a list of fake ProduceItems and populate into the recycler view.

Set up MainActivity to populate your RecyclerView, and add some fake data through the adapter.

Here's some sample test data:

```kotlin
//set up test data
val items = listOf(ProduceItem("Apples", "Fruit", "Apples are red."),
        ProduceItem("Bananas", "Fruit", "Bananas are tasty."),
        ProduceItem("Broccoli", "Vegetable", "Broccoli looks like little trees."),
        ProduceItem("Carrot", "Vegetable", "Bunnies like carrots."))
```

### You should now have an app that loads these basic items in a recyclerview. Something that looks like:

![task1_finished](http://i67.tinypic.com/25irnsk.png)

Oh, you can remove the FAB. You won't need it.
