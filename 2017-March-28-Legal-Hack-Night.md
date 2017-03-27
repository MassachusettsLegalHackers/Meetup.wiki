This page is for Legal Hack Night notes: https://www.meetup.com/Massachusetts-Legal-Hackers/events/238624120/

In advance of the hack night, we'll use the space below for gathering examples or samples of legal terms relevant to blockchain-backed individual identity apps, platforms, services and other systems, including click-through terms, user authorizations, B2B contract provisions, legal notices and other relevant system rules.

We'll assume a digital signature capability linked to digital identity provided to individual "Members" (account holders) by a US Federally Chartered Credit Union and legally deemed to be owned and controlled by the Member. Thanks to Toronto Legal Hackers for the open source code we will focus on for this legal hack!

From Toronto Legal Hackers' Matthew Rappard: 

I've uploaded to Github with a MIT license at https://github.com/TOLegalHackers/StonePaper

...I moved it all to Embark for you, this means  you should have a web gui to walk you through as well as Test to show how it's supposed to work.

Embark is here

https://github.com/iurimatias/embark-framework

You can follow the instruction and install it easily... I hope. After which you should install the Embark demo with

“Embark Demo”

Overwrite the files with these and it should run, simply type "Embark Simulator" in the command prompt to load the Simulator and "Embark Run" to run the simulation. You can also run "Embark Test" to test all the functions.

For security I don't think a Lawyer should ever directly modify the contract, I think it should always be done through another contract or a sub wallet, that has separate security or is maintained by a proper provider.

The solidity contract that run everything is under /app/contracts/StonePaper.sol . At the last minute I commented out some lines so it's a little messy.

The meta function is implemented in Tests but not in Embark project and many of the StonePaper's function aren't set up for proper testing but you should get the idea.

Last issue, in the web app for security reason you can only run many of the contract functions once. If you run them a second time it will throw a console error. 

GodAddress which is button 2, is required for Get Lawyer which is button 4.

