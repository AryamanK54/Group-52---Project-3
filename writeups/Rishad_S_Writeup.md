-- What changed from the spec, and why? --

My part was OrderUpModel, OrderBook, OrderUpController, OrderUpApp, and their tests.
The spec said the model keeps a current Order while the cashier builds it. I kept a list of items instead and only make the Order at submit. An Order needs a ticket number, and I did not want an abandoned order to use one up.
getStatus had to give back a status and a place in line, so we added StatusInfo.
The spec's quantity rule, 1 < q < 99, was a typo. It is 1 to 99.
Cancel and remake were not in the spec's controller. They became menu options 8 and 9.
The controller used to print the main menu itself. Now it uses MainMenuView.

-- Separation of concerns: Week 10 vs. now --

In Week 10, I thought it meant giving each class one job. Now, I think it means a change should stay in the part it belongs to. The controller decides what happens next, and it should never print or read anything.

-- Where did keeping the model and view apart pay off? --

Vanessa replaced the Java deque with her own LinkedDeque, and none of my tests had to change.
Aryaman added the JavaFX screens, and they call the same controller methods as the console. The model did not change for JavaFX.

-- What did adding the D4 feature reveal, and what would I draw differently? --

Rush orders were easy in the model. I added submitOrder(boolean rush), and the old submitOrder() just calls it with false.
The controller was harder. CashierView had no rush prompt yet, so my first version printed the rush message from the controller. That was the view's job, and it was fixed once the view had the method.
Moving Quit from 7 to 0 also broke about a dozen of my tests, because the menu numbers were typed into the test inputs.
If I started over, I would draw one small view interface for each role. The JavaFX screens had to extend the console views to fit the controller.

-- Where did MVC feel like overhead? --

One small message like "Order cancelled" needed a view method, a controller call, and a test, and they belonged to different people. Waiting on a teammate's method is why I printed from the controller at first.
The quantity range is also checked in two places, the controller and OrderItem. Both read the same two constants in Order, so there is still only one rule.

-- How did my approach to using GenAI shift? --

For Project 1 and Project 2, I used GenAI a lot for coming up with ideas but struggled to come up with a good use case for our actual project. Soon, I learned it was very useful for debugging and doing monotonous tasks such as creating test cases which I then began to use it for on the next deliverables. 
In this project I used Claude Code to draft my tests from our spec, and I reviewed and ran them.
What went poorly: on the first pass it decided to write my teammates' classes, so I had it move those out and only pull their real versions.
What went well was using it as a checker. Before each deliverable I had it run the program and compare the repo against the rubric. That is how we found that my three test classes do not run on Java 21.
The shift for me was from asking for code to asking it to prove the code works.
