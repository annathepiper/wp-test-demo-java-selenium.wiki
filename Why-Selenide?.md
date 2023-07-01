People familiar with how vanilla Selenium works in Java may be asking, "Why are you using a different type of framework here?"

I chose to use Selenide for a couple of reasons.

One: it takes care of worrying about the driver object for me, and doing the low-level processing necessary to find and interact with items on a page. I find this helpful, as it frees me up to focus on writing the actual test cases.

Two: I also like the shorter syntax the Selenide framework uses. While my personal coding style tends to be longer and more verbose than a lot of modern standards might consider readable, Selenide does help counteract that. Test cases I write with the Selenide framework are usually more concise than what they'd look like if I wrote them in vanilla Selenium. And, at the same time, more readable upon casual inspection.

See the [Selenide site](https://selenide.org/) for more information on the syntax it uses for test case writing.