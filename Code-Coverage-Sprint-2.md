We are writing pytest for all of our testing. 

We can see how many lines of our code are being tested by installing: <br/>
`conda install pytest-cov` <br/>

and then running: <br/>
`py.test --cov-report html --cov --verbose --cov-config .coveragerc`

If you would like to run the tests that modify your local elastic search run this prior to test:
`export PYTEST_ENV=build`

We omit any files that are external to us, like the RAKE code. 

It generates an html file like this one: (Generated February 26th 3pm)

![](https://raw.githubusercontent.com/CMPUT401-Find-an-Expert/Find-an-Expert/master/documents/code-coverage.png)