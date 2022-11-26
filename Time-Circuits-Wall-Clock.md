Here are a few photos of my custom Time Circuits Wall Clock.

Final result:

![IMG_9612](https://user-images.githubusercontent.com/76924199/204099156-5617a33b-9a9d-4155-98ab-da33364bfaf1.jpg)

![IMG_9613](https://user-images.githubusercontent.com/76924199/204099461-6499d8a4-4c8f-446c-b0a8-7ef13b558c67.jpg)

The clock replaced a failing QLOCKTWO so I made it the exact same size, 40x40cm (15.75x15.75in). 

The body is made from wood; the front is a 6.5mm (0.25in) plywood panel, the rest is made from birch, resulting is a very low weight.

![processed-40f4864a-b98b-482a-9e27-5b484d93d226_LMPGnUEC](https://user-images.githubusercontent.com/76924199/204100106-654882a2-c7f1-4d9e-90fc-3248b95ae4be.jpg)
![processed-84ba7b18-83d1-4b46-9e31-6df70d2fc600_1shrtVM7](https://user-images.githubusercontent.com/76924199/204100108-aeffe268-9d24-4bb2-9c40-7f77790ac6b1.jpg)
![processed-4875de71-211f-466e-ad6c-ee0993443041_foT9rLNA](https://user-images.githubusercontent.com/76924199/204100109-c0c827e6-13a7-4ba6-b7fe-b912e9db19b6.jpg)

![IMG_9607](https://user-images.githubusercontent.com/76924199/204100112-bcaf038d-556c-4e3d-8af1-829a8794cbef.jpg)

![IMG_9606](https://user-images.githubusercontent.com/76924199/204100117-0130b7cb-fb35-4d62-80e9-6c9a6b4a7c7d.jpg)

As for the 3D-printed parts: The three enclosures were glued together using industrial duct tape, with an offset of about 1cm (0.4in) to make the clock not too deep. On the back, I cut out space for the control board.

![processed-bc73fc63-353f-4a4d-8bca-9e554d9c6c18_i36KguoN](https://user-images.githubusercontent.com/76924199/204100473-c9e49008-bbae-47dd-92e0-0d3a165799e0.jpg)

The clock has an additional speedo display top left, a temperature and a light sensor.

![IMG_9608](https://user-images.githubusercontent.com/76924199/204100656-694719e1-5e24-4f05-b156-ca9cb2eee77e.jpg)
![IMG_9609](https://user-images.githubusercontent.com/76924199/204100668-afde5c6f-838b-4625-9627-8a5f8a45b3a2.jpg)

The images don't show the final cabling. I had some transmission issues due to bus length, so I made some changes; there are three i2c breakouts on the control board, and they are used as follows:

- the three displays are connected to a "hub" (3 JST XH sockets on a small PCB plus soldered-on cable to the control board's first i2c socket);
- the temperature and light sensors are daisy-chained, and the cable does not exceed 20cm (8in) from the control board's second i2c socket to the last sensor;
- the speedo display is on the third and last i2c socket on the control board, cable length is about 20cm (8in).




