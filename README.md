Demonstration : https://www.youtube.com/shorts/gUqwgbDPX_8 

There are many schemes to generate audio modulated plasma.
In this project we use the scheme of interrupting the power supply of a ZVS mazzili driver with a low side mosfet, as demonstrated in this following video by @motness "https://youtu.be/sErFXXM91ns"

But in our case ,instead of driving the gate via an arduino and an opto-isolator, we use an interrupter circuit that takes the audio signal from a phone's audio jack.

The interrupter conditions and amplifies the audio signal to drive the gate of the IRFP260N interrupter MOSFET, while optically isolating the audio source from the high voltage side as represented in the schematic.
![Schematic](Schematic.jpg)

***Main Power Supply : ![Main Power Supply](Main_Power_Supply.jpg) 
![Rectifier on heatsink](Rectifier.jpg) 

Two 230V to 12V UPS transformers in series, rectified by a KBPC5010 single phase full bridge rectifier module, then filtered by 2X 6800uF electrolytic capacitors in parallel .


***ZVS driver : ![Driver](Driver.jpg)
Two IRFP260N mosfets with an isolated 12V wall adapter as a gate supply , and 1uf 250V non polarized resonant tank capacitor, feedback diodes are UF4007, the chokes used are two rewound ATX power supply transformers (unlike what is shown in the pictures)

***Interrupter : ![Interrupter](Interrupter.jpg)
LM393 comparator compares the biased audio jack signal to a fixed reference (Vref > Vbias => Plasma extinguishes when signal is below or equal to zero ), its output drives the LED of an opto-coupler,the photo transistor side drives the bases of a complementary push-pull amplifier, which insures the fast switching of the interrupter MOSFET.The audio source side is powered by a 3.7V 18650 lithium cell , the MOSFET side is powered by another 12V adapter.

-- The interrupter switch's connections are shown in this figure : ![Interrupter Mosfet Connections.jpg](InterrupterMosfet.jpg) 
Orange connects to the source
Blue Connects to the drain
its gate and source are connected to the breadboard via a twisted pair cable to minimize the inductance of the gate loop
![Interrupter Mosfet Gate driver connetion.jpg](Gate.jpg)

---using a different 12V adapter insures that the ZVS driver always oscillates even when the audio signal is low or zero

****High voltage transformer : ![High Voltage Transformer](High_Voltage_Transformer.jpg)
we wound a 3 turns primary of 2.5mm isolated copper wire and (20kv/(37*pi))*3 = 516 turns (very approximate) secondary of 0.1mm enameled copper wire, on an old TV flyback transformer core, air gap is removed, and vegetable oil is used for isolation and cooling.

***Calculations : We have only made calculations concerning the interrupter circuit :
![Calculations_1](Calculations_1.jpg) 
![Calculations_2](Calculations_2.jpg) 
![Calculations_3](Calculations_3.jpg) 
![Calculations_4](Calculations_4.jpg) 
![Calculations_5](Calculations_5.jpg) 

***WaveForms : This is the output of the Phone's audio jack : 
![A Sample input Waveform](InputWaveform.jpg) 

This is the output of the Comparator (swings 0.2V to 3.2V) on channel 2, and the input on channel 1 : 
![Input_VS_Comparator_OUTPUT](Input_VS_Output.jpg)

The voltage Scale is 1V/div. as you can see, the comparator output is high when the input is above zero, and low when it is below zero. this causes the electrical arc to ignite (air heats up => positive pressure wave is formed) and extinguish (air cools down => negative pressure wave is formed) ( at the frequency and duty cycle of the musical audio signal), these variations in air pressure propagate as sound that can be heard.

It must be noted that this Scheme is only compatible with square wave music , the megalovania track can be found here : https://www.teslacoil.shop/pages/square-music 
And the phone volume must be raised to a maximum value, to ensure that the audio signal is 1Vp-p

The gate waveforms will be shown in a future update 

Contributors : 

Special thanks to the WAMEEDH scientific club as a whole for providing missing tools and materials.


Collaborators :
@AdemDjellabi : 

                -Preparing the HV Transformer Oil bath.

                -Helped in the soldering of the driver circuit.
                
                -Verifying the Breadboard Connections.
                
@Boussaad-BELOUNIS : -Replacing a Blown IRFP260N mosfet pair after Catastrophic failure, (in the first attempt , we used a DC flyback taken from an old TV, during operation, a corona discharge formed between the ferrite core and the primary coil ,subsequently,the mosfets failed and shorted out ,we suspect that the flyback was over-driven causing internal arcing to the core.

@yourduck : -Helped in the soldering of the Interrupter mosfet connections.

@dexterab : -Recording of the interrupter input and output signal waveforms.

@saadouali-hash : -Repairing the driver casing. 
                  -designing a pcb layout for the interrupter module. (to be shown in a future update).
                  -realizing the pcb board for the interrupter module. (to be shown in a future update).
                  -Studied the driver's operating principle under the guidance of Oussama Belabbas.


