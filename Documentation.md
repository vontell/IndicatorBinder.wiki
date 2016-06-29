The following is a list of generated documentation

### `public class PagerIndicatorBinder`

A class that binds together a ViewPager with a view that supports children. The position of the ViewPager will update the view with the children such that the current position is indicated

 * **Author:** Aaron Vontell
 * **Version:** 0.1

### `public static void bind(final @NonNull Context context, @NonNull ViewPager viewPager, @NonNull final ViewGroup indicatorContainer, @DrawableRes final int indicatorOnResource, @DrawableRes final int indicatorOffResource)`

Binds the viewPager to indicatorContainer, such that indicatorContainer has a list of indicators, all displaying the drawable at indicatorOffResource except for the ith child, where i is the position of the viewPager, and whose visual is given by indicatorOffResource. * Note that this attaches an OnPageChangeListener to viewPager. Also note that viewPager must have an adapter attached.

 * **Parameters:**
   * `context` — The calling application
   * `viewPager` — The ViewPager you wish to attach indicators to
   * `indicatorContainer` — The container that will hold each indicator resource
   * `indicatorOnResource` — The drawable to display for indicators that are not selected
   * `indicatorOffResource` — The drawable to display for the selected indicator

-------------------------------------------------------------------------------------
### `public class ImageAdapter extends PagerAdapter`

Class that serves ImageViews for a view pager, for effects such as a carousel

 * **Author:** Aaron Vontell
 * **Version:** 0.1

### `public ImageAdapter(Context context, int[] imageResources)`

Create an adapter that handles a slideshow of images

 * **Parameters:**
   * `context` — The calling activity
   * `imageResources` — The images to use within the slideshow, as drawable resources
