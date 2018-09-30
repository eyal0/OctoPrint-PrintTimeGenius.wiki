### Can't install / Command "python setup.py egg_info" failed / ImportError: cannot import name PrintTimeEstimator

Check that you are using a version of OctoPrint on or after 1.3.9rc1.  Check that you are also using the latest version of PrintTimeGenius.

If you want to use the latest OctoPrint, you can choose that in the settings.
![Oopen Software update settings then click on the wrench and then set to development](https://user-images.githubusercontent.com/109809/42742604-a8e69440-88c4-11e8-9b13-a6924b7f92da.png)

### Is it working?

If you see the gold star, it's working:

![print time with a gold star next to it](https://user-images.githubusercontent.com/109809/42742753-4f351186-88c6-11e8-9174-0d19d652e300.png)

Also, you should check that there are no errors in the log:

![Check the PrintTimeGenius log](https://user-images.githubusercontent.com/109809/42742839-0cce6c9c-88c7-11e8-9afe-4e4ccb7df74d.png)

### No gold star 🌟

After you upload, the file analysis begins. It is cancelled if printing starts and a log message to that effect is added to the PTG log.

To solve this problem, either wait a little between uploading and printing or enable the option to analyze while printing.