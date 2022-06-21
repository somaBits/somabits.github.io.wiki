# What You Need to Know

## What is a Soma Vibe?

Put simply, a Soma Vibe enables you to control the pattern and intensity of a vibration motor. You may find this, along with other parts of the Soma Bits toolkit, helpful for supporting your design process. 

For more in-depth coverage of the Soma Bits toolkit concept for sketching, composing, documenting, and sharing somatic experience, you can find our paper [here](https://dl.acm.org/doi/10.1145/3532106.3533510).

## Before You Start

It helps if you have a basic knowledge of soldering and reading schematics.

# Components 
<img src="https://user-images.githubusercontent.com/34097980/174071800-e0374812-4aaf-4722-85b4-43e35607527c.jpg" width=75% height=75%>

####

From left to right: 

* stripboard 
* Arduino UNO R3 (or any other Arduino compatible board)
* vibration motor 
* Adafruit DRV2605L Haptic Motor Controller with pins 
* terminal block with two ports 
* audio cable 
* breadboard cables 
* 2x 10k Ohm linear potentiometers 
* container (pictured here is a Tupperware container, upcycle whenever possible!) 
* zip ties or double-sided tape (not pictured) 

# Tools 

* wire cutter 
* wire stripper
* soldering iron 
* solder strip 
* safety glasses
* fume extractor
* third hand 
* X-ACTO knife 
* cutting mat 
* marker 
* drill 
* electrical tape

# Schematics/Stripboard layout

This schematic should give you an overview on how all components are connected on a strip board.

**Keep in mind that this is from the top view.**

<img src="https://user-images.githubusercontent.com/103489802/174732460-7edd632c-6fec-4837-ac3c-f886f150c2ab.png" width=100% height=100%>

The first schematic shows the stripboard without DRV2605. Notice that the tracks are separated right in the middle.

<img src="https://user-images.githubusercontent.com/103489802/174732801-acc91505-786f-4eec-9a7d-5b99bdbba1ee.png" width=100% height=100%>
The second schematic shows the DRV2605 driver in place.

# Assembly 

## Step 1: Arranging the Components 

This will help you get an idea of how you want to space things out, how much of your stripboard you will need, and how things will fit in your container of choice. 

<img src="https://user-images.githubusercontent.com/34097980/174073670-3a34f8c9-e62e-4525-beee-1ceb311498fe.jpg" width=50% height=50%>

####

Remember to leave two rails free for power and ground. You may find it helpful to mark them on your board like so. 

<img src="https://user-images.githubusercontent.com/34097980/174074744-27ce83c2-086d-4536-b49c-364d33c5dc4f.jpg" width=50% height=50%>

## Step 2: Solder on Components 

We went with the potentiometers first because they’re the largest thing to go on the stripboard, and their spacing affects the usability of the Soma Bit. 

<img src="https://user-images.githubusercontent.com/34097980/174075179-e8d2a0e0-03b9-401f-bb1d-e61e2e7f9e24.jpg" width=50% height=50%>

####

Next, solder the pins onto the driver before placing onto the stripboard. You can use a breadboard to hold the pins in place while attaching the driver. Remember to wear safety goggles and solder in a well-ventilated area. 

<img src="https://user-images.githubusercontent.com/34097980/174075559-357df074-4362-4c94-9d2a-1b0729e49c72.jpg" width=50% height=50%>

Solder the driver in place. 

## Step 3: Power Wires 

Lay down wires between the soldered components and your designated power rails. You may need to strip the tips and expose the core if you’re not using solderless wires. Estimate how much wire you need by deciding where you’ll pin each end before cutting, accounting for a few millimeters extra going into the stripboard.

<img src="https://user-images.githubusercontent.com/34097980/174077258-d182a706-9330-435e-b732-72f950c9c7f1.jpg" width=50% height=50%>

####

It can be helpful to color code your wires. Red for power and black or blue for ground is a conventional choice.

<img src="https://user-images.githubusercontent.com/34097980/174077843-d71a5ef7-de5d-4f45-8b6d-14ccb1ea8ddf.jpg" width=50% height=50%>

####

Solder in place.

## Step 4: Cutting the Stripboard to Size

Decide how much working space you need on the stripboard and score a line with an X-ACTO knife. 

<img src="https://user-images.githubusercontent.com/34097980/174078819-7d2cb167-fdc1-477a-aca1-f7b7ae1d0d5b.jpg" width=50% height=50%> 

####

Break off the excess. You might want to place the terminal boxes down at this point, aligning them with the tracks that are connected with the motor pins. 

<img src="https://user-images.githubusercontent.com/34097980/174079249-e9beae4f-5d1a-4f6c-98fa-5313fbba0215.jpg" width=50% height=50%>

## Step 5: Mounting Parts to the Container  

Place the stripboard and Arduino approximately where you want them to go into your container. Use this as a guideline and mark where you need to cut into your container.  

<img src="https://user-images.githubusercontent.com/34097980/174081134-095bb6c5-2432-44fb-8c0f-9553ed443be2.jpg" width=50% height=50%>

####

There are four holes on the edges of the Arduino where you can thread zip ties through them for mounting. Alternatively, you can use double-sided tape to attach it to the container. If you decide you want your USB B port accessible without having to open a lid, make sure it’s facing out and draw a guideline to where it sits.

<img src="https://user-images.githubusercontent.com/34097980/174081405-93ad19ac-de37-491f-84b1-e15dc8f372b8.jpg" width=50% height=50%>

####

Cut and drill away!  

<img src="https://user-images.githubusercontent.com/34097980/174081880-7dca3ec1-ad85-4551-8b04-eb52d3c4eb1d.jpg" width=50% height=50%>
<img src="https://user-images.githubusercontent.com/34097980/174081905-20aeacdf-5fe9-4dbd-9ae4-e89eb164742c.jpg" width=50% height=50%>

####

Check to make sure everything lines up and make new cuts or holes as needed. When you’re satisfied, attach the Arduino with zip ties or double-sided tape. 

<img src="https://user-images.githubusercontent.com/34097980/174082256-33fe0cc9-6e46-43f3-a64c-b459906663a6.jpg" width=50% height=50%>

## Step 6: Connecting the Stripboard and the Arduino 

You now need to connect the components on the stripboard to the Arduino. Follow the schematic as needed. We opted for solderless wires this time around. Make sure they’re long enough to sit comfortably in the container as you want them. Solder in place. 

<img src="https://user-images.githubusercontent.com/34097980/174082676-491a7151-dfa4-48c7-8bc5-5a6da88275e4.jpg" width=50% height=50%>

## Step 7: Connecting the Vibration Motor  

Finally, the V motor needs to be attached to the stripboard.   

Take your audio cable and separate the two wires at the tip, then expose both cores. Repeat this for the other end.  

<img src="https://user-images.githubusercontent.com/34097980/174083292-6c4d0861-bcb1-44bd-a384-f60cb202b3db.jpg" width=50% height=50%>

####

There should be two wires attached to the V motor, and two exposed wires from your audio cable. Pair them up (doesn’t matter which) and solder them together, then wrap the soldered section in tape for protection.  

<img src="https://user-images.githubusercontent.com/34097980/174083658-51363f70-1ea9-4022-99b0-6f453cdf9a2d.jpg" width=50% height=50%>
<img src="https://user-images.githubusercontent.com/34097980/174083838-558f4b4f-e955-49d9-8cdc-aa45b4b5fd5a.jpg" width=50% height=50%>

####

Take the other end of the audio cable and place the wires into the two terminal blocks, then tighten the screws to lock the wires in place. 

<img src="https://user-images.githubusercontent.com/34097980/174084143-4c0b8a43-8b29-451e-b143-cccecdded838.jpg" width=50% height=50%>

####

You may choose to cut a slot for the audio cable to stick out of the container while keeping the lid locked, as we opted to do. 

<img src="https://user-images.githubusercontent.com/34097980/174084350-33ea9da9-00c4-4047-bc0a-2c898001630b.jpg" width=50% height=50%>

####

## Step 8: Done!

Put the lid in place, and the Soma Bit is assembled! Grab a USB cable and plug it in to test it.

<img src="https://user-images.githubusercontent.com/34097980/174084623-4a678358-82db-4137-abca-1f1fbcbbef19.jpg" width=50% height=50%>






















