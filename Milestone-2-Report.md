## Introduction
The chosen project is called ByteWalk, and it is a photo-sharing web application built in Django. We found it by searching Github for Django projects that did not already have Github Actions set up. The reason for seeking out a Django project was that all group members are confident using Python, and two out of three group members have experience using Django. ByteWalk is a full-stack, non-trivial web application that has had multiple contributors over the last two years. There is a lot of refactoring potential for this project, since it uses Django 3 rather than Django 4, which is the current Django version. It will also be interesting to explore because it involves complex features such as authentication and file sharing.

## Code Smells
Code smells: describe the identified code smells and how you identified them
(List all Code Smells with short description )
### Long Method - users_list()
Normally methods are long because, over time, more and more code gets added. This was not the case with this function, it was long because it was poorly designed to use loops to filter database results and even had a redundant loop. This is not only a bad practice, but also is much slower than filtering using the database and was very hard to read. This is what we were working with before:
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
Note: comments were added to this code by me for both my and your understanding. <br/>To refactor this I used a mixture of Django QuerySet and Raw SQL to query the database. Ideally, I would've just used Django QuerySet, but I found it very difficult to do multiple joins in a single query to retrieve friends of friends (Many to Many to Many) in Django QuerySet so I used Raw SQL to accomplish this query. After the refactor, tests were confirmed to pass locally and through the configured testing workflow for the last milestone. The method now looks like this: 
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


## Testing code

ByteWalk originally had no tests. For the previous milestone we created a basic test to verify that registration works. For this milestone we needed to test each endpoint that the refactored code modified. 

### Test - users_list()
For this endpoint, a test was created that creates 100 users, gives each of them 5 friends and then executes the endpoint. This test was confirmed to pass before and after the refactor. 

## Refactoring
Refactoring (include a subsection for each code smell)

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
