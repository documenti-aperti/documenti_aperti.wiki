
The scanning phase has to be done with the IRIScan book 5 wifi model.
After finishing the scanning phase, you must activate the wifi feature.
The raspberry is always listening for a wifi connection and automatically connects to the scanner after it finds it’s wifi.
The raspberry takes all the scans, in .JPEG format (300 DPI), puts them in a queue and deletes them from the scanner.
As soon as an internet connection is avaible (via Ethernet or wifi), the raspberry connects to it and starts sending 
images with it's elaboration requests to the server of documenti_aperti (powered by DigitalOcean and offered by Open Sensor Data).
An elaboration request includes an Ocr request and a PDF_conversion_of_the_project request.
From documentiaperti.org the user can log-in with the raspberry's account (it's password is shown ONLY the FIRST TIME
the raspberry is turned on and WON'T be shown again) to have access to a GUI through which is possible to revise the
Ocr of the whole project's PDF using the py-tesseract library.


The documenti_aperti project is born as a fork of the paesaggi_aperti project, created by the National Center of
Research of Florence (Consiglio Nazionale delle Ricerche di Firenze) as a mean to let researchers to share not only
their scientific report, but also everything that has been done behind the research.
documenti_aperti follows this path and wants to offer a way to answer the loss and forgetfulness of old texts.