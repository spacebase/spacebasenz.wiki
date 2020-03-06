<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Status](#status)
- [Prep an image](#prep-an-image)
- [Add a slide in the drupal admin config](#add-a-slide-in-the-drupal-admin-config)
- [Fill out the slide](#fill-out-the-slide)
- [Managing slides](#managing-slides)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Status

As of this writing, the slider is on dev, not prod.  This page needs Mikes attention.

## Prep an image

1. Use this Photoshop template:
[slide-template.psd](/uploads/491708c48c9d3760d0c0d1dc2098172e/slide-template.psd)

 * Image size should be 1500x900 pixels (although if you're working with the template above, you can resize your image after placing it in the template).
 * The image needs to be free from a lot of contrast/noise on the left side and bottom of the right, as this is where `text` will appear on desktop/mobile, respectively. 
 * The focal point of the image should be in the center, below the top 1/5th of the image (where the menu bar overlays) 

2. Place the photo on the layer labeled "paste photo here", below the dark gradient overlays. The overlays will help the text be even more readable. 

3. If you're proficient enough in photoshop/gimp, blurring the left side and lower right a little will also help put the upper right area in focus. 


## Add a slide in the drupal admin config

1. Log in as admin to spacebase.co
1. Choose the Content main menu item
1. Click the Add Content Button
1. Choose Slide as the content type and fill in the form

You should see this:

![Screen_Shot_2018-07-31_at_4_40_21_PM](/uploads/766bb0443860550e3b8c7aa2c009541f/Screen_Shot_2018-07-31_at_4_40_21_PM.png)
## Fill out the slide

![slider-2](/uploads/562b3f76ba48b88717227708dbc5bd91/slider-2.png)
1. The `title` field of the slider content type doesn't display, its primary purpose is to identify the slides within the admin interface. 
2. The `text` field is where to put all copy for the slide.  
3. Open your image, and open the template in Photoshop/Gimp.
   1. Copy your image, then paste it into the layer of the template labeled "paste photo here."  
      ![Screen_Shot_2018-08-16_at_2_41_18_PM](/uploads/c4de04a7098e29a64ede4e6fe0ec243b/Screen_Shot_2018-08-16_at_2_41_18_PM.png)    
   2. Save the template as a new file (jpg or png). 
   3. `Upload` this new image.
4. Enter the `button text` and `button URL` to complete the slide.


## Managing slides

If you want to stop a slide from displaying on the home page you simply need to unpublish it. Click the unpublish tab here when you have the slide open for editing:  
![Screen_Shot_2018-08-16_at_3_12_32_PM](/uploads/5989567c5a553bb33657e035e1cc39ae/Screen_Shot_2018-08-16_at_3_12_32_PM.png)  
Currently there isn't any way of changing the ordering of the slides. They are sorted by their Authored On date.