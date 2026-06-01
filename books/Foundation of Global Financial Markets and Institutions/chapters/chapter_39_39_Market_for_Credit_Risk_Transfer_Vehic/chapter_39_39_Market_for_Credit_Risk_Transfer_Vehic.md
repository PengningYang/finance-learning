# <span id="page-1303-0"></span>**39**

# **Market for Credit Risk Transfer Vehicles**

### **CONTENTS**

## **[Learning Objectives](#page-1303-1)**

## **[Credit Derivatives](#page-1305-0)**

[ISDA Documentation](#page-1307-0)

[Reference entity and reference obligation](#page-1307-1)

[Credit events](#page-1307-2)

## **[Credit Default Swaps](#page-1309-0)**

[Single-Name CDSs](#page-1311-0)

[Basket CDSs](#page-1313-0)

[CDS Index](#page-1314-0)

## **[Collateralized Debt Obligations](#page-1316-0)**

[Structure of a CDO](#page-1317-0)

[Future of CDO Products](#page-1318-0)

## **[Credit-Linked Notes](#page-1320-0)**

## **[Concerns about CRT Vehicles](#page-1320-1)**

[Transfer of Risk May Not Be Clean](#page-1321-0)

[Market Participants May Fail to Understand the Risks](#page-1322-0)

[Concentration of Risk Is Potentially High](#page-1323-0)

[Adverse Selection May Occur](#page-1325-0)

## **[Key Points](#page-1325-1)**

**[Questions](#page-1327-0)**

## <span id="page-1303-1"></span>**Learning Objectives**

After reading this chapter, you will understand:

•  what a credit risk transfer vehicle is;

- •  what a credit derivative is;
- •  the purpose of a credit derivative;
- •  types and classification of credit derivatives;
- •  how a credit event can be defined;
- •  what a credit default swap is;
- •  the different types of credit default swaps: single-name credit default swap, basket default swap, and credit default swap index;
- •  what is meant by a collateralized debt obligation, collateralized bond obligation, and collateralized loan obligation;
- •  the difference between a collateralized debt obligation and an assetbacked security;
- •  the structure of a collateralized debt obligation;
- •  the difference between an arbitrage and a balance sheet transaction;
- •  the economics underlying an arbitrage transaction;
- •  the motivation for a balance sheet transaction;
- •  what a synthetic collateralized debt obligation is and the motivation for its creation;
- •  what a credit-linked note is; and
- •  concerns with the new credit risk transfer vehicles.

The development of the derivatives markets prior to the turn of the twentyfirst century provided participants in financial markets with efficient vehicles for the transfer of interest rate, price, and currency risks, as well as for enhancing the liquidity of the underlying assets. However, the market for the efficient transfer of credit risk has developed only recently. As explained in chapter 10, credit risk is the risk that a debt instrument will decline in value as a result of the borrower's inability (real or perceived) to satisfy the contractual terms of its borrowing arrangement. In the case of corporate debt obligations, credit risk encompasses default, credit spread, and rating downgrade risks.

The most obvious way for a financial institution, such as a bank, to transfer the credit risk of a loan it has originated is to sell it to another party. Loan covenants typically require that the borrower be informed of the sale.

<span id="page-1305-2"></span>The drawback of a sale in the case of bank loans (more specifically, leveraged loans) is the potential impairment of the originating financial institution's relationship with the corporate borrower whose loan is sold. As explained in chapter 26, syndicated loans overcome the drawback of an outright sale, because banks in the syndicate may sell their loan shares in the secondary market. The sale may be through an assignment or through participation. Although the assignment mechanism for a syndicated loan requires the approval of the borrower, participation does not, because the payments are merely passed through to the purchaser and therefore the borrower need not know about the sale.

Another form of credit risk transfer (CRT) vehicle developed in the 1980s is securitization. In a securitization, a financial institution that originates loans and receivables pools them and sells them to a special-purpose vehicle (SPV). The SPV obtains funds to acquire the pool of loans by issuing securities. Payment of interest and principal on the securities issued by the SPV is obtained from the cash flow of the pool of loans. Although the financial institution employing securitization retains some of the credit risk associated with the pool of loans and receivables, as determined by the risk retention requirements described in chapter 27, the majority of the credit risk is transferred to the holders of the securities issued by the SPV.

<span id="page-1305-0"></span>Two relatively recent CRT vehicles are credit derivatives and collateralized debt obligations (CDOs). For financial institutions, **credit derivatives**, particularly credit default swaps (CDSs), allow the transfer of credit risk to another party without the sale of the loan. A CDO is an application of the securitization technology, but we will explain how it differs from the types of securitization discussed in chapter 27. Credit derivatives can be used to create CRT products. The two most common products employing CDSs are synthetic CDOs and credit-linked notes. In this chapter, we describe all these CRT products: credit derivatives, CDOs, synthetic CDOs, and credit-linked notes.

<span id="page-1305-1"></span>Although our focus in this chapter is on the transfer of corporate credit risk, credit derivatives and CDOs also have been used to transfer sovereign credit risk and municipal credit risk.[1](#page-1328-0)

Credit derivatives are used by institutional portfolio managers in the normal course of activities to more efficiently control the credit risk of a portfolio or the balance sheet of a financial institution and to transact more efficiently than by transacting in the cash market. For example, credit derivatives provide a mechanism for portfolio managers to more efficiently short a credit-risky security than by shorting in the cash market, which is often difficult to do. For traders and hedge fund managers, credit derivatives provide a means for leveraging an exposure in the credit market.

Credit derivatives can be characterized in several ways. One such categorization is shown in [figure 39.1.](#page-1306-0) Some of the derivatives identified in the figure are not true credit derivatives in that they do not provide protection against credit risk only. Instead, they provide protection against both interest rate risk and credit risk.

<span id="page-1306-2"></span><span id="page-1306-1"></span><span id="page-1306-0"></span>![](images/_page_1306_Figure_2.jpeg)

**[Figure 39.1](#page-1306-1)** Categorization of credit derivatives.

By far the most popular type of credit derivative is the **credit default swap** (CDS). Not only is this form of credit derivative the most commonly used stand-alone product, it is also used extensively in products known as **structured credit products**. A CDS is probably the simplest form of CRT vehicle among all credit derivatives, and according to the British Bankers' Association, it is the dominant form of credit derivative. We will look at the different types of CDSs later in the chapter. In this section, we discuss an

important market development that fostered the growth of this market: the standardized documentation for the contract.

#### <span id="page-1307-0"></span>**ISDA Documentation**

Prior to 1998, the development of the credit derivatives market was hindered by the lack of standardization of legal documentation. Every trade (i.e., the buying and selling of a credit derivative contract) had to be customized. In 1998, the **International Swap and Derivatives Association** (ISDA) developed a standardized contract that could be used by parties to trades of a credit derivatives contract. **ISDA documentation** is primarily designed for CDSs, but the contract form is sufficiently flexible that it can be used for other types of credit derivatives.

<span id="page-1307-3"></span><span id="page-1307-1"></span>**Reference entity and reference obligation**   The documentation identifies the reference entity and the reference obligation. The **reference entity** is the issuer of the debt instrument and hence is also referred to as the **reference issuer**. It could be a corporation or a sovereign government. The **reference obligation**, also referred to as the **reference asset**, is the particular debt issue for which the credit protection is being sought. For example, a reference entity could be Ford Motor Credit Company. The reference obligation would be a specific Ford Motor Credit Company bond issue.

<span id="page-1307-2"></span>**Credit events**   Credit derivative products have a payout that is contingent on a **credit event** occurring. The ISDA provides definitions of credit events. The *1999 ISDA Credit Derivatives Definitions* (referred to as the "1999 Definitions") provides a list of eight credit events: (1) bankruptcy, (2) credit event on merger, (3) cross acceleration, (4) cross default, (5) downgrade, (6) failure to pay, (7) repudiation/moratorium, and (8) restructuring. These eight event categories attempt to capture every type of situation that could cause the credit quality of the reference entity to deteriorate or the value of the reference obligation to decline.

**Bankruptcy** is defined as a variety of acts that are associated with bankruptcy or insolvency laws. **Failure to pay** results when a reference entity fails to make one or more required payments when due. When a reference entity breaches a covenant, it has defaulted on its obligation.

When a default occurs, the obligation becomes due and payable prior to the scheduled due date had the reference entity not defaulted. This is referred to as an **obligation acceleration**. A reference entity may disaffirm or challenge the validity of its obligation. This is a credit event that is covered by **repudiation/moratorium**.

The most controversial credit event that may be included in a credit derivative product is restructuring of an obligation. A **restructuring** occurs when the terms of the obligation are altered so as to make the new terms less attractive to the debtholder than the original terms. The changes would typically include, but are not limited to, one or more of the following: (1) a reduction in the interest rate, (2) a reduction in the principal, (3) a rescheduling of the principal repayment schedule (e.g., lengthening the maturity of the obligation) or the postponement of an interest payment, or (4) a change in the level of seniority of the obligation in the reference entity's debt structure.

The reason restructuring is so controversial is that a protection buyer benefits from the inclusion of restructuring as a credit event and feels that eliminating restructuring as a credit event will erode its credit protection. The protection seller, in contrast, would prefer not to include restructuring, because even routine modifications of obligations that occur in lending arrangements would trigger a payout to the protection buyer. Moreover, if the reference obligation is a loan and the protection buyer is the lender, there is a dual benefit for the protection buyer to restructure a loan. The first benefit is that the protection buyer receives a payment from the protection seller. The second benefit is that accommodating restructuring fosters a relationship between the lender (who is the protection buyer) and its customer (the corporate entity that is the obligor of the reference obligation).

<span id="page-1308-0"></span>Because of this problem, the *Restructuring Supplement to the 1999 ISDA Credit Derivatives Definitions* (the "Supplement Definition"), issued in April 2001, provided a modified definition for restructuring. There is a provision for limiting the reference obligations in connection with the restructuring of loans made by the protection buyer to the borrower that is the obligor of the reference obligation. This provision requires the following conditions to qualify for a restructuring: (1) there must be four or more holders of the

reference obligation, and (2) there must be a consent to the restructuring of the reference obligation by a supermajority (66⅔%). In addition, the supplement limits the maturity of reference obligations that are physically deliverable when restructuring results in a payout triggered by the protection buyer.

As the credit derivatives market developed, market participants learned a great deal about how to better define credit events, particularly with the record level of high-yield corporate bond default rates in 2002 and the sovereign defaults, especially the experience with the 2001–2002 Argentina debt crisis. In January 2003, the ISDA published its revised credit events definitions in the *2003 ISDA Credit Derivative Definitions.* The revised definitions reflected amendments to several of the definitions for credit events set forth in the 1999 Definitions. Specifically, there were amendments for bankruptcy, repudiation, and restructuring.

The major change was to restructuring, whereby the ISDA allows parties to a given trade to select from among the following four definitions: (1) **no restructuring**, (2) **full** or **old restructuring**, which is based on the 1999 Definitions, (3) **modified restructuring**, which is based on the Supplement Definition, and (4) **modified modified restructuring**. The last choice is new and was included to address issues that arose in the European market.

## <span id="page-1309-0"></span>**Credit Default Swaps**

CDSs are used to shift credit exposure to a credit protection seller. Their primary purpose is to hedge the credit exposure to a particular asset or issuer. A CDS in which there is one reference entity is called a **single-name CDS**. When there are multiple reference entities (e.g., 10 high-yield corporate bonds of 10 different issuers), it is referred to as a **basket CDS**. A **CDS index** has multiple entities, as in a basket CDS. However, unlike a basket CDS, there is a standardized basket of reference entities.

In a CDS, the protection buyer pays a fee to the protection seller in return for the right to receive a payment conditional on the occurrence of a credit event by the reference obligation or the reference entity. Should a credit event occur, the protection seller must make a payment to the protection buyer.

The interdealer market has evolved to where single-name CDSs for corporate and sovereign reference entities are standardized. Although trades between dealers have been standardized, nonetheless, occasional trades in the interdealer market use a customized agreement. For portfolio managers seeking credit protection, dealers are willing to create customized products. The tenor, or length of time of a CDS, is typically five years. Portfolio managers can have a dealer create a tenor equal to the maturity of the reference obligation or construct one for a shorter period to match the manager's investment horizon.

<span id="page-1310-0"></span>CDSs can be settled in cash or physically. Physical delivery means that if a credit event as defined by the documentation occurs, the reference obligation is delivered by the protection buyer to the protection seller in exchange for a cash payment. Because physical delivery does not rely on obtaining market prices for the reference obligation when determining the amount of the payment in a single-name CDS, this method of delivery is more efficient.

The payment by the credit protection seller if a credit event occurs may be a predetermined fixed amount, or it may be determined by the decline in value of the reference obligation. When the reference entity is a corporate bond or a sovereign bond, the standard single-name CDS is fixed based on a notional amount. When the cash payment is based on the amount of asset value deterioration, this amount is typically determined by a poll of several dealers. If no credit event has occurred by the maturity date of the swap, both sides terminate the swap agreement, and no further obligations are incurred.

The methods used to determine the amount of the payment obligated of the protection seller under the swap agreement can vary greatly. For instance, a CDS can specify the exact amount of payment that will be made at the contract date by the protection seller should a credit event occur. Conversely, the CDS can be structured so that the amount of the swap payment by the seller is determined after the credit event has occurred. Under these circumstances, the amount payable by the protection seller is determined based on the observed prices of similar debt obligations of the reference entity in the market.

In a typical CDS, the protection buyer pays for the protection premium over several settlement dates rather than up front. A standard CDS specifies quarterly payments.

<span id="page-1311-0"></span>**Single-Name CDSs**

Let's work through the mechanics of a single-name CDS. Assume that the reference entity is XYX Corporation and the underlying is \$10 million par value of XYZ bonds. The \$10 million is the notional amount of the contract. The **swap premium**—the payment made by the protection buyer to the protection seller—is 200 basis points.

The standard contract for a single-name CDS calls for a quarterly payment of the swap premium. The quarterly payment is determined using one of the day count conventions in the bond market. The day count convention used for CDSs is actual/360, the same convention used in the interest rate swap market. A day convention of actual/360 means that to determine the payment in a quarter, the actual number of days in the quarter is used and 360 days are assumed for the year. Consequently, the swap premium payment for a quarter is given by the following:

<span id="page-1311-1"></span>For example, assume a hypothetical CDS where the notional amount is \$10 million and there are 92 actual days in a quarter. Because the swap premium is 200 basis points (0.02), the quarterly swap premium payment made by the protection buyer would be

In the absence of a credit event, the protection buyer will make a quarterly swap premium payment over the life of the swap. If a credit event occurs, two things happen. First, no further payments of the swap premium are made by the protection buyer to the protection seller. Second, a **termination value** is determined for the swap. The procedure for computing the termination value depends on the settlement terms provided for by the swap. This will be either physical settlement or cash settlement. The market practice for settlement for single-name CDSs is physical delivery.

With **physical settlement**, the protection buyer delivers a specified amount of the face value of bonds of the reference entity to the protection seller. The protection seller pays the protection buyer the face value of the bonds. Because all reference entities that are the subject of CDSs have many issues outstanding, there will be alternative issues of the reference entity that the protection buyer can deliver to the protection seller. These issues are known as **deliverable obligations**. The swap documentation will set forth the characteristics necessary for an issue to qualify as a deliverable obligation. Recall that for Treasury bond and note futures contracts, the short has the choice of which Treasury issue to deliver from among those the exchange specifies as acceptable for delivery. The short will select the issue cheapest to deliver, and the choice granted to the short is effectively an embedded option. The same is true for physical settlement of a single-name CDS. From the list of deliverable obligations, the protection buyer will select for delivery to the protection seller the cheapest-to-deliver issue.

<span id="page-1312-1"></span>[Figure 39.2](#page-1312-0) shows the mechanics of a single-name CDS. The cash flows are shown before and after a credit event occurs. It is assumed in the figure that there is physical settlement.

<span id="page-1312-0"></span>![](images/_page_1312_Figure_2.jpeg)

**[Figure 39.2](#page-1312-1)** Mechanics of a single-name credit default swap with physical delivery.

Single-name CDSs can be used in the following ways by portfolio managers:

- •  The liquidity of the swap market compared to the corporate bond market makes it more efficient to obtain exposure to a reference entity by taking a position in the swap market rather than in the cash market. To obtain exposure to a reference entity, a portfolio manager would sell protection and thereby receive the swap premium.
- •  Conditions in the corporate bond market may be such that it is difficult for a portfolio manager to sell the current holding of a corporate bond of an issuer for which it has a credit concern. Rather than selling the current holding, the portfolio manager can buy protection in the swap market.
- <span id="page-1313-1"></span>•  If a portfolio manager expects that an issuer will have difficulties in the future and wants to take a position based on that expectation, it will short the bond of that issuer. However, shorting bonds in the corporate bond market is difficult. The equivalent position can be obtained by entering into a swap as the protection buyer.
- •  A portfolio manager seeking a leveraged position in a corporate bond can do this in the swap market. The economic position of a protection buyer is equivalent to a leveraged position in a corporate bond.

#### <span id="page-1313-0"></span>**Basket CDSs**

With a basket CDS, or simply "basket default swaps," the time when a payout must be made needs to be specified. For example, if a basket credit default swap has 10 reference obligations, does a credit event for just one of the 10 reference obligations result in the triggering of a payment by the protection seller? It depends. Basket default swaps can be structured in different ways.

In the simplest case, if any one of the reference obligations defaults, there is a payout and then termination of the swap. This type of swap is referred to as a **first-to-default basket swap**. Similarly, if a payout is triggered only after two reference obligations default, the swap is referred to as a **secondto-default basket swap**. In general, if it takes *k* reference obligations to trigger a payout, the swap is referred to as a *k***-to-default basket swap**.

<span id="page-1314-1"></span>Unlike that for a single-name CDS, the preferred settlement term for a basket CDS is cash settlement. With **cash settlement**, the termination value is equal to the difference between the nominal amount of the reference obligation for which a credit event has occurred and its market value at the time of the credit event. The termination value is then the amount of the payment made by the protection seller to the protection buyer. No bonds are delivered by the protection buyer to the protection seller. The documentation for the basket CDS will set forth how the market value at the time of the credit event is determined.

