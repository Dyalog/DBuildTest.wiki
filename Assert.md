_(introduced with v1.70)_

`Assert` can be used to write tests as you may know them from other environments. The function verifies that ⍺≡⍵ and will signal an event so that the test-fn immediately ends. There are several options to pass a message to the environment about the error:

* the easiest way to document a failing Assert is by adding a comment to the line that contains the `Assert` statement. The error message will show the line with the failing test, so it'll be directly commented:
````
sink←1 Assert 0.5+0.4   ⍝ this should not fail with value 0.5+0.5!
````
The result of DTest will then be:
````
       test_assert: Test returned character value = "Assertion failed: ERROR 777        
       test_assert[6] sink←1 Assert 0.5+0.4   ⍝ this should not fail with value 0.5+0.5!
````

* if the line would get too long when a comment is added, you can also place the comment in the line immediately preceding or following the test and it will be shown in the result as well:
````
       test_assert: Test returned character value = "Assertion failed:  this should not fail with value 0.5+0.5!
       test_assert[7] sink←1 Assert 0.5+0.4                                                                     
````
