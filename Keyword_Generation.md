### [Key Generator Class Diagram](https://github.com/CMPUT401-Find-an-Expert/Find-an-Expert/blob/master/images/uml/Key_Generator.png)
The Key Generator does the bulk of the work in the system, though as of now it is quite vague. Much of our task is to create multiple approaches to generating keywords, and so we do not have hard requirements regarding their internal workings. We've laid out a simple class that we can create many implementations of, each providing a new method of creating keywords. 

Each approach will be registered with the Keyword Generator, which will iterate over all the registered approaches when generating keywords. It will return a structure of <approach_id, Array<keywords: String>> pairs which will let the user know which keywords generated each keyword.
<p align="center">
<img src="https://raw.githubusercontent.com/CMPUT401-Find-an-Expert/Find-an-Expert/master/images/uml/Key_Generator.png" width="90%" alt="Key Generator Class Diagram"/>
</p>
