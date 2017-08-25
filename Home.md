Welcome to the LTE mirror wiki!

Please note: refers to 3GPP TS36 series.

Please refer to:

   Book for 4G LTE/LTE-A     : **_<4G LTE/LTE-Advanced for Mobile Broadband>_**

   Share technology note     : **_http://www.sharetechnote.com/_**

   LTE frame generation      : **_http://dhagle.in/LTE_** 

   Quora in LTE University   : **_http://lteuniversity.com/ask_the_expert/default.aspx**

   Quora in Research gate    : **_https://www.researchgate.net/home_**

   Cornell University Library: **_https://arxiv.org/_**.

# LTE procedure
## 1. Cell Search when Initial Synchronization
Physical Cell Identities(PCI) is 504, and packed into 168 cell ID groups such that each cell ID group contains three sectors.
### 1.1 FDD frame structure
![FDD downlink symbol](https://github.com/hansance/ltemirror/blob/master/36_211_Fig4_1_1_FDD_DL_FrameStructure.PNG)
![FDD downlink frame](https://github.com/hansance/ltemirror/blob/master/FDD_DL_FrameStructure_Symbols.PNG)
![](https://github.com/hansance/ltemirror/blob/master/PSS%20and%20SSS%20in%20FDD%20Frame%20structure.png)

(refers to section 6.11 in 3GPP TS36.211)
### 1.2 PSS(Primary Synchronization Signal)
![](https://github.com/hansance/ltemirror/blob/master/LTE_PSS_SymbolGeneration_01.png)

Pay attention: **_l_** is 6.

(refers to Section 6.11.1 in 3GPP TS36.211)
### 1.3 SSS(Secondary Synchronization Signal)
![](https://github.com/hansance/ltemirror/blob/master/LTE_SSS_SymbolGeneration_01.png)
![](https://github.com/hansance/ltemirror/blob/master/LTE_SSS_SymbolGeneration_02.png)
![](https://github.com/hansance/ltemirror/blob/master/LTE_SSS_REMap_01.png)

Pay attention: **_l_** is 5.

(refers to Section 6.11.1 in 3GPP TS36.211)
***
## 2. Deriving System Information

## 3. Random Access procedure 

# LTE data procedure
## 1 Multiple access

The multiple access scheme for the LTE physical layer is based on Orthogonal Frequency Division Multiplexing (OFDM) with a cyclic prefix (CP) in the downlink, and on Single-Carrier Frequency Division Multiple Access (SC-FDMA) with a cyclic prefix in the uplink and sidelink. To support transmission in paired and unpaired spectrum, two duplex modes are supported: Frequency Division Duplex (FDD), supporting full duplex and half duplex operation, and Time Division Duplex (TDD). 

(refers to Section 4.2.1 in 3GPP TS36201-e10)
***
## 2 channel coding and interleaving
The channel coding scheme for transport blocks in LTE is Turbo Coding with a coding rate of R=1/3, two 8-state constituent encoders and a contention-free quadratic permutation polynomial (QPP) turbo code internal interleaver (except for downlink transport blocks in NB-IoT operation). 
Before the turbo coding, transport blocks are segmented into byte aligned segments with a maximum information block size of **_6144_** bits. Error detection is supported by the use of **_24_** bit CRC. 

(refers to Section 4.2.3 in 3GPP TS36201-e10)
***
## 2.1 TBS
How to determine Transport Block Size(TBS)? For example: if the data required to be transported is 4000bit and also UE report CQI is 7. how E-NB to determine the TBS?

[_Answer_]:
* if CQI=7; then MCS=13(Mapping Algrithm is not known. **_TBD_**)
* Lookup Table 7.1.7.1, then TBS index=12.
* Lookup Table 7.1.7.2.1, then TBS=4136(it is closet to 4000bit), and PRB=18.
* Calculate Code Rate(CR), to check whether it across MAX CR(**_0.369_**)

How to calculate Code Rate? (**_TBD_**)

### 2.1.1 CQI
Channel Quality Indicate(CQI) is reported by UE to Base Station(BS)/Evolved NodeBase(E-NB).

![](https://github.com/hansance/ltemirror/blob/master/CQI-table.png)

(refers to section 7.2.3 in 3GPP TS36213-880 Table 7.2.3)
***
### 2.1.2 MCS
Modulation and Coding Scheme(MCS) is mapped from CQI. what is the mapping algorithm?(**_TBD_**)

![](https://github.com/hansance/ltemirror/blob/master/MCS-TBS-Mapping.png)

(refers to Section 7.1.7.1 in 3GPP TS36213-880 Table 7.1.7.1)
***
### 2.1.3 TBS
Transport Block Size(TBS) is mapped from MCS index.

![](https://github.com/hansance/ltemirror/blob/master/TBS-Table.png)

(refers to Section 7.1.7.2.1 in 3GPP TS36213-880 Table 7.1.7.2.1)
## 2.2 Code Block Size (CBS)-(Code Block Segmentation and Code Block CRC attachement)

The input bit sequence to the code block segmentation is denoted by , where B > 0. If B is larger than the maximum code block size Z, segmentation of the input bit sequence is performed and an additional CRC sequence of L = 24 bits is attached to each code block.  
The maximum code block size is:
-	Z = 6144.
If the number of filler bits F calculated below is not 0, filler bits are added to the beginning of the first block. 

Note that if B < 40, filler bits are added to the beginning of the code block. 

Pseudo code as below:

**_CB numbers = ceil [ (TBsize + 24bitsCRC) / (6144MaxCBS - 24bitsCRC) ]_**

(refers to section 5.2.1 in 3GPP TS36.212-880)

