# Accounting

## Information

**Accounting** is the systematic process of recording, classifying, summarizing, and reporting financial transactions
of an organization. It provides the financial information needed for management decisions, tax compliance, and
stakeholder reporting.

Key accounting branches:

* **Financial accounting** — preparation of external financial statements (balance sheet, income statement, cash flow).
* **Management accounting** — internal reports for operational decision-making.
* **Tax accounting** — compliance with tax laws and preparation of tax declarations.

### Core accounting concepts

* **Double-entry bookkeeping** — every transaction has equal debit and credit entries.
* **Accrual basis** — revenue and expenses are recorded when they occur, not when cash changes hands.
* **Cash basis** — revenue and expenses recorded only when cash is received or paid.
* **Chart of accounts** — structured list of all accounts used by an organization.

## Estonian accounting

Estonian accounting is governed by the **Accounting Act (Raamatupidamise seadus)** and the Estonian Generally
Accepted Accounting Principles (Estonian GAAP), published by the Accounting Standards Board (Raamatupidamise Toimkond,
RTK). Larger companies may also prepare IFRS-compliant statements.

Key requirements for Estonian entities:

* Every registered legal entity must keep accounts.
* Annual reports must be submitted to the **Business Register** within 6 months of the financial year end.
* Bookkeeping may be done in Estonian or another language, but the annual report must be in Estonian.
* Source documents must be retained for **7 years**.

### Key Estonian tax declarations related to accounting

* **TSD** — monthly employer tax declaration (income and social tax). See [tsd.md](tsd.md).
* **KMD** — VAT return (käibemaksudeklaratsioon), monthly or quarterly.
* **INF** — various informational declarations to EMTA.

### Software commonly used in Estonia

* Directo
* Merit Aktiva
* Netvisor
* SAP / Microsoft Dynamics for larger companies

### Cash inflows

* **$C_{\text{in}}$** (*Cash Inflow* — kogu sissetulev raha kokku)
    * **$C_{\text{op}}$** (*Operating* — äritegevuse laekumised)
        * **$R_s$** (*Sales Revenue* — kaupade/teenuste müük, ilma KM-ita)
        * **$AR_{\text{col}}$** (*Accounts Receivable* — vanade arvete laekumised)
        * **$O_{\text{op}}$** (*Other Operating* — muud äritulud / tegevustoetused)
    * **$C_{\text{inv}}$** (*Investing* — investeerimistegevuse laekumised)
        * **$A_{\text{sale}}$** (*Asset Sales* — põhivara/seadmete müük)
        * **$D_{\text{rec}}$** (*Dividends* — saadud dividendid)
        * **$I_{\text{rec}}$** (*Interest* — saadud intressid)
    * **$C_{\text{fin}}$** (*Financing* — finantseerimistegevuse laekumised)
        * **$L_{\text{in}}$** (*Loans* — võetud laenud)
        * **$E_{\text{in}}$** (*Equity* — omanike / investorite sissemaksed)
    * **$C_{\text{pass}}$** (*Pass-through* — läbijooksev / vahendatud raha)
        * **$T_{\text{vat}}$** (*VAT Collected* — kliendilt kogutud käibemaks)
        * **$P_{\text{esc}}$** (*Escrow / Agency* — kolmandate isikute raha)
    * **$C_{\text{other}}$** (*Other / Non-operating* — muu erakorraline raha)
        * **$G_{\text{in}}$** (*Gifts / Donations* — vastutasuta annetused ja toetused)
* **$C_{\text{out}}$** (*Cash Outflow* — kogu väljaminev raha kokku)
    * **$C_{\text{op,out}}$** (*Operating Cash Outflows* — äritegevuse väljamaksed)
        * **$E_{\text{cogs}}$** (*Cost of Goods Sold* — otsesed müügikulud: tooraine, kaup, alltöövõtt)
        * **$E_{\text{op}}$** (*Operating Expenses* — üldised tegevuskulud)
            * **$E_{\text{sal}}$** (*Salaries & Payroll* — palgad ja tööjõumaksud)
            * **$E_{\text{rent}}$** (*Rent & Utilities* — rent, elekter, küte, vesi)
            * **$E_{\text{it}}$** (*IT & Infrastructure* — serverid, tarkvaralitsentsid, domeenid)
            * **$E_{\text{mkt}}$** (*Marketing & Sales* — reklaam, turundus, müügikulud)
            * **$E_{\text{adm}}$** (*Admin & Services* — raamatupidamine, õigusabi, pangatasud, kindlustus)
        * **$AP_{\text{pay}}$** (*Accounts Payable Payments* — eelmiste perioodide võlgade/arvete tasumine)
    * **$C_{\text{inv,out}}$** (*Investing Cash Outflows* — investeerimistegevuse väljamaksed)
        * **$CapEx$** (*Capital Expenditures* — põhivara ost: seadmed, kinnisvara, sõidukid)
        * **$I_{\text{out}}$** (*Investments Made* — investeeringud teistesse ettevõtetesse, väärtpaberitesse)
    * **$C_{\text{fin,out}}$** (*Financing Cash Outflows* — finantseerimistegevuse väljamaksed)
        * **$L_{\text{out}}$** (*Loan Repayments* — laenude põhiosa tagasimaksed)
        * **$I_{\text{paid}}$** (*Interest Paid* — makstud laenuintressid)
        * **$D_{\text{paid}}$** (*Dividends Paid* — omanikele makstud dividendid)
        * **$E_{\text{buy}}$** (*Equity Buybacks* — oma osade tagasiost / osakapitali vähendamine)
    * **$C_{\text{pass,out}}$** (*Pass-through Cash Outflows* — läbijooksva / vahendatud raha edasimaksmine)
        * **$T_{\text{vat,out}}$** (*VAT Paid* — riigile makstud käibemaks)
        * **$P_{\text{esc,out}}$** (*Escrow / Agency Payouts* — kolmandatele isikutele / autoritele edasimakstav raha)
    * **$C_{\text{tax}}$** (*Corporate Income Tax* — ettevõtte tulumaks, nt dividendide või erisoodustuste pealt)
    * **$C_{\text{other,out}}$** (*Other Non-operating Outflows* — muud erakorralised väljamaksed)
        * **$F_{\text{pen}}$** (*Fines & Penalties* — trahvid, viivised)
        * **$G_{\text{out}}$** (*Donations / Gifts* — annetused ja kingitused)

### MISC

* **$C_{\text{out}}$** (*Cash Outflow* — kogu väljaminev raha kokku)
    * **$P_{\text{esc}}$** (*Escrow / Agency Payout* — autoritele edasimakstav osa)
    * **$E_{\text{op}}$** (*Operating Expenses* — ärikulud kokku)
        * **$E_{\text{el}}$** (*Electricity Expense* — elektrikulu)
        * **$E_{\text{srv}}$** (*Server Expense* — serverikulud)

* **$P_{\text{net}}$** (*Net Profit* — puhaskasum, $R_s - E_{\text{op}}$)
* **$CF_{\text{net}}$** (*Net Cash Flow* — netorahavoog, $C_{\text{in}} - C_{\text{out}}$)

**g** (growth rate, suhteline ehk protsentuaalne kasv)

**$R_{\text{b}}$** or **$R_{\text{0}}$** - base rate

**$g_{\text{R}}$** = **$R_{\text{1}}$** - **$R_{\text{0}}$** / **$R_{\text{0}}$**

**$ΔR$** (delta R) =  **$R_{\text{1}}$** - **$R_{\text{0}}$**

## Usage, tips and tricks

* Always keep source documents (invoices, contracts, bank statements) for 7 years.
* Reconcile bank accounts monthly to catch discrepancies early.
* Use separate bank accounts for business and personal transactions.
* For VAT-registered entities, file KMD on time — late filing incurs penalties.

## See also

* [Estonian Accounting Act (Riigi Teataja)](https://www.riigiteataja.ee/akt/125052012016?leiaKehtiv)
* [Accounting Standards Board (RTK)](https://www.fin.ee/finantspoliitika-valissuhted/arvestusvaldkond/raamatupidamise-toimkond)
* [EMTA — taxes and declarations](https://www.emta.ee/)
* [TSD declaration](tsd.md)
* [Bills](bills.md)
