Codeception has an awesome [documentation](https://codeception.com/docs/) the problem is that sometimes what you are looking for is not easy to find.

# Verbose output

With ```-debug``` parameter you eanble the verbose output. Also with ```codecept_debug``` you can print in the console when execute Codeception tests.

# Execute only a suite

This is quite easy ```codecept run acceptance``` or ```codecept run wpunit```.

# Record what Acceptance are doing

There is an extension that do automatically for you, [check it](https://codeception.com/extensions#Recorder).

# Execute only failed tests

Check the [docs](https://codeception.com/extensions#RunFailed), in few words ```codecept run -g failed```

# Execute oonl a specific test

```codecept run tests/unit/MyTest.php:testMeNow```