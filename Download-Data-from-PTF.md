For RR Lyra in particular, here's a list of known stars: [http://rr-lyr.irap.omp.eu/dbrr/rrdb-V2.0_01.1.php?en](http://rr-lyr.irap.omp.eu/dbrr/rrdb-V2.0_01.1.php?en)

Go to [https://irsa.ipac.caltech.edu/cgi-bin/Gator/nph-scan?mission=irsa&submit=Select&projshort=PTF](https://irsa.ipac.caltech.edu/cgi-bin/Gator/nph-scan?mission=irsa&submit=Select&projshort=PTF)
That is the IRSA IPAC catalog of all of Caltech's observation things. It is a database with images and catalogs, and is what I am using for testing.

1st select the PTF Lightcurve table.
1. Enter the RA DEC from GEOS into the "Coordinate or Object name" box to search for the object.
2. Query constraints (selecting what data from the table you want) can be entered at the bottom of the page.
3. Click on the button "To Time Series Tool"
4. To download the images, select all of the data points (or check if you want to omit any and omit those), and click prepare download in the top right corner. (If you've selected them all, the points on the graph should all be yellow)

Next, find the lightcurve information:
1. Follow the same steps as finding the images, except after you click to time series tool, click "Download Lightcurve Table"
2. Then, copy the entire page that it opens up, and paste it into a text file.

Then, SFTP those files to starmaker in the method of your preference!
