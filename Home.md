Welcome to the expandableWidget wiki!

##default sample code
```java

        final LinearLayout container = (LinearLayout) findViewById(R.id.expanded_menu_list);

        final toggleWatcher tw = new toggleWatcher(); //init your own item watcher
           for (int i = 0; i < 3; i++) {
            ArrayList<DataBind> h = new ArrayList<DataBind>();
            h.add(new DataBind("sfsf6", "Sfs4e"));
            h.add(new DataBind("5s3fsf5", "2Sfs"));
            //adding as many as items you want

            CatelogViewBuilder cb = new CatelogViewBuilder();
            cb.enableFBSpring(true)
                    .preset_src(R.drawable.bike, getResources().getDimension(R.dimen.home_collapsed))
                    .rndColor()
                    .setDataList(h)
                    .setWatcher(tw);

            CatelogView c = new CatelogView(this, cb);
            container.addView(c);

        }
        //add back to the container of the watcher
        tw.addContainer(container);

    }

```
##advanced sample code
=======
```java
/**
BUILDING DEFAULT IMAGE BACKGROUND
**/
CatelogViewBuilder cb = new CatelogViewBuilder(this);
cb.preset_src(IMAGE_URL, THE_HEIGHT_INT).rndColor().setImageTitle(TITLE_STRING).setDataList(bb);
container.addView(cb.create());
```
##Fragment Implementations
=======
```java
/**
BUILDING A CUSTOM FRAGMENT HEADER
**/
CatelogViewBuilder cb = new CatelogViewBuilder(this);
cb.setHeaderFragment(YOUR_FRAGMENT_CLASS.class).setDataList(THE_LIST_DATA_BINDING).setFragmentHeight(RES_ID_OF_DIMENSION);
container.addView(cb.create());
```
