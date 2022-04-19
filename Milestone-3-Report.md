## Introduction
The chosen project is called ByteWalk, and it is a photo-sharing web application built in Django. We found it by searching Github for Django projects that did not already have Github Actions set up. The reason for seeking out a Django project was that all group members are confident using Python, and two out of three group members have experience using Django. ByteWalk is a full-stack, non-trivial web application that has had multiple contributors over the last two years. There is a lot of refactoring potential for this project, since it uses Django 3 rather than Django 4, which is the current Django version. It will also be interesting to explore because it involves complex features such as authentication and file sharing.

## Feature 
### Hide Likes Count (Taimur)
In 2021, Instagram & Facebook introduced a feature in an attempt to 'depressurize' users on the social apps. This feature allowed users to hide likes from posts. When we started working on ByteWalk, I realized it was also a similar social media app. It only seemed fitting to give the users of ByteWalk a similar choice to hide likes. 

### Add Interests to Profile (Eric)
It's common for social media apps to ask some of your interests so they can recommend better content. It, therefore, makes sense for ByteWalk to also have an interests feature. This feature is just to add interests to the user's profile. It will need an additional page to add interests and users should be able to delete only their own interests. 


## Bug
### Conditional Rendering in Navigation Bar (Kathryn)

In the navigation bar of the original app, one of the items ("Friends") is conditionally rendered so that it displays only when the user is logged in, which makes sense because the link goes to a view that requires login. But other navbar items that link to views requiring login are not conditionally rendered and always display ("Add New Friends" and the "Search Posts" feature.

For consistency, either all or none of the links to views requiring login should be conditionally rendered. I chose to conditionally render all such fields (i.e. hide them when the user is not logged in, and show them when the user is logged in).

## Implementation
### Hide Likes Count (Taimur)

At first glance, ‘hiding likes’ seems to be an easy problem to solve. However, if it was that easy, Facebook & Instagram wouldn’t have taken too long to incorporate it into their apps. Things were slightly different in ByteWalk. To give the users a choice to activate the feature, I had to create a checkbox that would act as a toggle for them. Before that, I also had to determine an ideal place to put the toggle. ByteWalk didn’t have any user’s settings, instead it had an ‘Update Profile’ section. Without changing the code too much that it becomes a whole new app, I decided to place the toggle in that section as user’s would come to ‘update’ their profile which would contain that setting.

![UpdateProfileChanged](https://user-images.githubusercontent.com/55566505/160216706-a11db9ff-114f-45bb-9978-b093d3b4aae2.jpg)

For this I used Django’s Forms and Models. In user.models.py, I added a new BooleanField which would act as my checkbox for the Hide Likes toggle. I did the same in user.forms.py. 
```
class ProfileUpdateForm(forms.ModelForm):
      hide_like_counts = forms.BooleanField(required=False)

class Meta:
      model = Profile
      fields = ['bio', 'image', 'hide_like_counts']
```

``` 
class Profile(models.Model):
    …
    hide_like_counts = models.BooleanField(default=False)
    …
```
The toggle’s value (1 or 0) was recorded by using the ‘ProfileUpdateForm’, which stored the value in our model.
Next step was to change the if conditions within the HTML as the views would use these to render the content. After adding another condition to account for the ‘hide_like_counts’ in the concerned HTML files, it was time to change the views.
I worked on feed.views.py and checked with the urls.py file to see which view rendered which HTML. After finding which functions I’d need to work on, I began by analyzing the functions to see how I could incorporate my feature. I used Django’s QuerySet to get the value for ‘hide likes’ toggle.

```hide_like_counts = Profile.objects.filter(user=user, hide_like_counts=True)```

I then sent this variable to render in the respective HTML using the variable I had already provided.

Finally, this is what it looks like now:

![toggle-off](https://user-images.githubusercontent.com/55566505/160216394-5783d7d5-0e79-411d-a92f-74df14b7aca0.png)                    
![LikeCountVisible](https://user-images.githubusercontent.com/55566505/160216623-56b1640b-72d7-4e9b-97a0-24178a9dc07e.png)    

---

![toggle-on](https://user-images.githubusercontent.com/55566505/160216488-f2aab6c2-9aa2-46db-81fd-d71e4a382f83.png)

![LikeCountHidden](https://user-images.githubusercontent.com/55566505/160216601-4159817b-c54f-426e-9a8f-3910b0658db7.png)

### Conditional Rendering in Navigation Bar (Kathryn)
Conditional rendering is a common strategy for full-stack web applications that generate html based on code. Rather than having a separate html file for every possible case, blocks of code are added into the html file. In Django, template files prepare the html to return using a domain-specific language called "Django template language". Within Django template language, "tags" (identified using {% and %} notation) specify logic to be used when deciding how to generate the html file to be returned from the endpoint. Conventionally Django template language belongs in "template" files within the application (these are html files located in a directory named "templates", and templates are referenced/returned by views based on the name of the template file).

To conditionally render the required navigation bar items, I added (and moved existing) tags surrounding them in the template files.

_example: feed/templates/layout.html_
``` 
{% if user.is_authenticated %}
  <a class="nav-item nav-link" href="{% url 'users_list' %}">Add New Friends</a>
  <a class="nav-item nav-link" href="{% url 'friend_list' %}" >Friends</a>
  ....
{% else %}
  ....
{% endif %}
```

### Add Interests (Eric)

To add interests to the users profile we needed to add a new class to the models and link it to the profile in a many-to-many fashion. This will automatically make the new tables we need in the database in the form of migrations. To make and run these migrations in Django you need to run `python manage.py makemigrations`, then `python manage.py migrate`. 

The way the interests work is fairly simple. They are many to many so any profile can have as many interests as they want and any interest can has as many profiles linked to it as needed. Everytime an interest is added that has not been added by a different user, we need to first add it to the interest table. This will enable us in the future to suggest friends based on having similar interests or even suggest posts that are posted by users with similar interests.

Once the proper tables are created, we can then add interests to the profile page. We first need to modify the view function corresponding to the profile page to add the interests to the context that gets passed into the template. Fortunately django provides an easy way to do this with QuerySet, I did this and limited it to 5 interests so the card doesn't stretch out the page too much. The template then needs to be modified to take the data that was passed in and render it on the screen. I generally avoid frontend at all costs, but it was fairly simple to get this working based on the friend requests section of the same page. I had to add in some conditional rendering because we want to be able to view the interests on the profiles of all users, but we only want to be able to edit them if we are that user.

Once we were able to display the interests, we needed to add a page to add interests. I did this based on the search user page. The UI is a little but wonky, where the search bar is in the top navigation bar, but it worked nonetheless. The new page uses this bar and an add button that allow the use to add interests and the rest of the page show interest and show a brief overview of the profile. The users are additionally able to delete the interests from here.

Finally we need to add the proper view functions to add the interests, show the new interests page and delete the interests. I did this with two separate view functions; one to delete and one to show and add based on the HTTP method. The delete function takes in the name of the interest and deletes the link between the logged in user and the interest. The function to show the new page and add the new interests checks the HTTP method 
, then adds the new interest or gets their interests and sends then new template with their interests loaded in. 

[Issue](https://github.com/kgabriel113/ByteWalk/issues/32) 

[Pull Request](https://github.com/kgabriel113/ByteWalk/pull/33)

## Test
### Hide Likes Count (Taimur)
Testing was done manually by checking variables being sent to the HTMLs and seeing if the changes actually took place, as shown in the screenshots above.

### Interests 
Testing was also done manually by adding interests to various users and checking if they are in the database, then deleting the interests and checking if they were taken out of the database. 

### Conditional navbar render
A test suite was written in feed/tests.py to ensure expected navbar item behavior with the logged in/out state of the user (using the default "/" home endpoint). If the user is logged out (default state), navbar items "Add New Friends", "Friends", "Profile", "Create Post", "Search posts" and "Logout" should not appear. If the user is logged in, those fields should appear but "Register" and "Login" should not appear. Regardless of state, the name "ByteWalk" should appear in the html response.

## Team work log 
|**Date**|**Description**|**Contributors**|**Duration**|
|:-------:|:----:|:----:|:-----:|
|24-03-2022|Created Milestone 3 report skeleton|Taimur|10m|
|24-03-2022|Identified Feature to incorporate (Research)|Taimur|1h|
|25-03-2022|Implemented new feature - Hide Likes Count |Taimur|8h|
|26-03-2022|Added Feature content into Report|Taimur|45m|
|27-03-2022|Added Implementation content into Report|Taimur|1h|
|14-04-2022|Tested & Added Test content into Report|Taimur|30m|
|15-04-2022|Debug database issue|Kathryn|1h|
|15-04-2022|Choosing feature or bug|Kathryn|1h|
|15-04-2022|Fix bug: conditional navbar rendering|Kathryn|30m|
|15-04-2022|Work on report|Kathryn|20m|
|17-04-2022|Choose feature|Eric|20m|
|17-04-2022|Work on Feature|Eric|2h 30m|
|17-04-2022|Work on Report|Eric|30m|
|18-04-2022|Write tests and add results to report|Kathryn|30m|

