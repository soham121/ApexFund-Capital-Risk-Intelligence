# Run the Power BI source project

1. On Windows, install/open a Power BI Desktop version that supports Power BI Projects (PBIP), PBIR and TMDL.
2. Extract the contents of the portfolio folder into `C:\ApexFundPortfolio\` so that the workbook is located at exactly `C:\ApexFundPortfolio\Dataset\ApexFund_Synthetic_Dataset_v6_Corrected.xlsx`.
3. Open `Dashboard/ApexFund_Capital_Phase09_Working.pbip` from the extracted folder. Keep the report and semantic-model folders alongside it.
4. If you choose a different installation location, update the nine Excel source references through Power Query (or edit the TMDL source path in the copy while the project is closed) to point to the extracted workbook. Refresh locally and accept any appropriate local-file connection prompts.
5. If your organization permits, use Desktop Save As to make your own PBIX copy. Do not overwrite the owner's accepted original.

The original accepted file and backup were not modified. This source-only distribution excludes workstation-specific .pbi caches; the nine Excel paths were rewritten to the path above. No new Desktop refresh was performed on this distribution, so use the included screenshots to see the accepted report irrespective of local setup. No service credentials or live data connection is supplied. 
