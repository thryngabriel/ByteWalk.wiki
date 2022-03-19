## Introduction
The chosen project is called ByteWalk, and it is a photo-sharing web application built in Django. We found it by searching Github for Django projects that did not already have Github Actions set up. The reason for seeking out a Django project was that all group members are confident using Python, and two out of three group members have experience using Django. ByteWalk is a full-stack, non-trivial web application that has had multiple contributors over the last two years. There is a lot of refactoring potential for this project, since it uses Django 3 rather than Django 4, which is the current Django version. It will also be interesting to explore because it involves complex features such as authentication and file sharing.

## Code Smells
Code smells: describe the identified code smells and how you identified them
(List all Code Smells with short description )
### 1. Long Method - users_list()
[Link to Issue](https://github.com/kgabriel113/ByteWalk/issue/18)<br/>
Normally methods are long because, over time, more and more code gets added. This was not the case with this function, it was long because it was poorly designed to use loops to filter database results and even had a redundant loop. This is not only a bad practice, but also is much slower than filtering using the database and was very hard to read. I identified this code smell by reading through the code of the project and notice this function being much longer than the others in the same file, I did not use any code smell detection tools. This is what we were working with before:
```
@login_required
def users_list(request):
    users = Profile.objects.exclude(user=request.user)
    sent_friend_requests = FriendRequest.objects.filter(from_user=request.user)
    my_friends = request.user.profile.friends.all()
    sent_to = []
    friends = []
	#  friends of my friends
    for user in my_friends:
        friend = user.friends.all()
        for f in friend:
            if f in friends:
                friend = friend.exclude(user=f.user)
        friends += friend
	# remove the mutual friends 
    for i in my_friends:
        if i in friends:
            friends.remove(i)
	# remove myself if I'm in the list
    if request.user.profile in friends:
        friends.remove(request.user.profile)
	# gets a random group of at most 10 users
    random_list = random.sample(list(users), min(len(list(users)), 10))
	# removes them if they are already friends
    for r in random_list:
        if r in friends:
            random_list.remove(r)
    friends += random_list

	# go through each one of my friends and remove them if they somehow got put in there even though we already checked
    for i in my_friends:
        if i in friends:
            friends.remove(i)
	# now get the list of sent friend requests
    for se in sent_friend_requests:
        sent_to.append(se.to_user)
    context = {
        'users': friends,
        'sent': sent_to
    }
    return render(request, "users/users_list.html", context)
```
Note: comments were added to this code by me for both my and your understanding. <br/>

### 2. Code Duplication - my_profile() and profile_view()
The same code is written twice in my_profile() and profile_view(), which is a code duplication smell. These functions are in views.py; in Django, "view" functions are responsible for handling web endpoints (similar to a controller in traditional MVC). I found the code smell because when I was in the process of fixing another code smell (primitive obsession, smell #3 in this report) I realized I had started editing profile_view() when I had originally noticed the issue in my_profile().

my_profile() duplicated code:
`
@login_required
def my_profile(request):
	p = request.user.profile
	you = p.user
	sent_friend_requests = FriendRequest.objects.filter(from_user=you)
	rec_friend_requests = FriendRequest.objects.filter(to_user=you)
	user_posts = Post.objects.filter(user_name=you)
	friends = p.friends.all()

	# is this user our friend
	button_status = 'none'
	if p not in request.user.profile.friends.all():
		button_status = 'not_friend'

		# if we have sent him a friend request
		if len(FriendRequest.objects.filter(
			from_user=request.user).filter(to_user=you)) == 1:
				button_status = 'friend_request_sent'

		if len(FriendRequest.objects.filter(
			from_user=p.user).filter(to_user=request.user)) == 1:
				button_status = 'friend_request_received'

	context = {
		'u': you,
		'button_status': button_status,
		'friends_list': friends,
		'sent_friend_requests': sent_friend_requests,
		'rec_friend_requests': rec_friend_requests,
		'post_count': user_posts.count
	}

	return render(request, "users/profile.html", context)
`

profile_view() duplicated code:
`
p = Profile.objects.filter(slug=slug).first()
	u = p.user
	sent_friend_requests = FriendRequest.objects.filter(from_user=p.user)
	rec_friend_requests = FriendRequest.objects.filter(to_user=p.user)
	user_posts = Post.objects.filter(user_name=u)

	friends = p.friends.all()

	# is this user our friend
	button_status = 'none'
	if p not in request.user.profile.friends.all():
		button_status = 'not_friend'

		# if we have sent him a friend request
		if len(FriendRequest.objects.filter(
			from_user=request.user).filter(to_user=p.user)) == 1:
				button_status = 'friend_request_sent'

		# if we have recieved a friend request
		if len(FriendRequest.objects.filter(
			from_user=p.user).filter(to_user=request.user)) == 1:
				button_status = 'friend_request_received'

	context = {
		'u': u,
		'button_status': button_status,
		'friends_list': friends,
		'sent_friend_requests': sent_friend_requests,
		'rec_friend_requests': rec_friend_requests,
		'post_count': user_posts.count
	}

	return render(request, "users/profile.html", context)
`


### 3. Primitive Obsession - my_profile() (and profile_view())
In the my_profile endpoint, part of preparing information to fill out the returned html page template is determining whether a given user has sent or received a friend request from the logged-in user. (This code is also duplicated in profile_view(), which is smell 2 in this report). One of the "returned" values to be sent to the template is button_status. Its value is a string corresponding to some state (business). The way this part of the code is written is also smelly because it uses a mutable variable to track the state of button_status, and the value of button_status often changes from an incorrect value to a correct value.




## Testing code

ByteWalk originally had no tests. For the previous milestone we created a basic test to verify that registration works. For this milestone we needed to test each endpoint that the refactored code modified. 

### Test - users_list()
For this endpoint, a test was created that creates 100 users, gives each of them 5 friends and then executes the endpoint. This test was confirmed to pass before and after the refactor. 

### Test - my_profile()
This endpoint test asserts that the /my-profile/ endpoint still works, before and after refactoring changes impacting the endpoint (my_profile() in users/views.py). It is part of a test suite and shares its setup with the next test (test_some_profile()) since both endpoints require login. The setup logs in a default user. This test is part of the coverage for changes for smells 1 and 2 in this report (code duplication and primitive obsession).

### Test - test_some_profile()
After the setup (shared with the my_profile test), this endpoint test asserts that the /users/<slug>/ endpoint still works before and after related refactoring changes. This test is the other part of the coverage for changes for smells 1 and 2 in this report (code duplication and primitive obsession).

## Refactoring
Refactoring (include a subsection for each code smell)
### Refactor user_list()
[Link to PR](https://github.com/kgabriel113/ByteWalk/pull/20) <br/>
I wanted to refactor this function to make it shorter and remove some of the for loops involved in the function. When I read and understood what it was doing, my plan shifted to use the database to query the data instead of using python loops. Django provides the QuerySet class to help with querying the database, this is ideally what should be used in this case.

I ended up using a mixture of Django QuerySet and Raw SQL to query the database. Ideally, I would've just used Django QuerySet, but I found it very difficult to do multiple joins in a single query to retrieve friends of friends (Many to Many to Many relationship) in Django QuerySet so I used Raw SQL to accomplish part of this query. After the refactor, tests were confirmed to pass locally and through the configured testing workflow for the last milestone. The method now looks like this: 
```
@login_required
def users_list(request):
	
	friendsOfFriends = request.user.profile.friendsOfFriends()
	randomUsers = Profile.objects.exclude(user=request.user).exclude(id__in=friendsOfFriends.values("id")).order_by('?')[:10]
	users = list(friendsOfFriends) + list(randomUsers)
	context = {
		'users': users,
		'sent': FriendRequest.objects.filter(from_user=request.user).exclude(to_user__in=request.user.profile.friends.values('id').all())
	}
	return render(request, "users/users_list.html", context)
```
which uses this model method that I created: 
```
def friendsOfFriends(self):
	# SQL query to get all friends of friends of a user. 
	# Ideally I would do this with a django query set but I am not sure how to do it.
	return Profile.objects.filter(id__in=RawSQL("\
			SELECT f2.to_profile_id FROM users_profile_friends as f1 \
			LEFT JOIN users_profile_friends as f2 ON f1.to_profile_id = f2.from_profile_id \
			WHERE f1.from_profile_id = %s \
		", (self.id,)))
```


### Refactoring 1: describe the planned refactoring, describe which steps where performed and how (e.g., using the IDE). Use screen shots where appropriate. Describe an assessment of the merit of the result.  Demonstrate that the refactoring has not broken the software (run the unit tests)
### Refactoring 2: …

## Team work log 
|**Date**|**Description**|**Contributors**|**Duration**|
|:-------:|:----:|:----:|:-----:|
|16-03-2022|Fixed _test_login_ test|Taimur|10m|
|16-03-2022|Identified code smell|Eric|45m|
|17-03-2022|Fixed Google Cloud Storage blocking enpoints|Eric|2h|
|17-03-2022|Wrote tests to test my smell code before and after fix|Eric|1h|
|17-03-2022|Attempted to fix users/views.py user_list() smell|Eric|2h|
|17-03-2022|Created Milestone 2 report skeleton|Taimur|10m|
|18-03-2022|fixed user_list() smell|Eric|1h| 
|18-03-2022|Added my contributions to report|Eric|1h|
