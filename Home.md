SELECT 
 C."CardCode" AS "Customer Code",
 C."CardName" AS "Customer",
 SUM(CASE WHEN YEAR(R."DocDate") = 2025 THEN RCT2."SumApplied" ELSE 0 END) AS "Total 2025",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '04-2025' THEN RCT2."SumApplied" ELSE 0 END) AS "April-25",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '05-2025' THEN RCT2."SumApplied" ELSE 0 END) AS "May-25",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '06-2025' THEN RCT2."SumApplied" ELSE 0 END) AS "June-25",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '07-2025' THEN RCT2."SumApplied" ELSE 0 END) AS "July-25",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '08-2025' THEN RCT2."SumApplied" ELSE 0 END) AS "Aug-25",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '09-2025' THEN RCT2."SumApplied" ELSE 0 END) AS "Sep-25",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '10-2025' THEN RCT2."SumApplied" ELSE 0 END) AS "Oct-25",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '11-2025' THEN RCT2."SumApplied" ELSE 0 END) AS "Nov-25",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '12-2025' THEN RCT2."SumApplied" ELSE 0 END) AS "Dec-25",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '01-2026' THEN RCT2."SumApplied" ELSE 0 END) AS "Jan-26",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '02-2026' THEN RCT2."SumApplied" ELSE 0 END) AS "Feb-26",
SUM(CASE WHEN TO_VARCHAR(R."DocDate", 'MM-yyyy') = '03-2026' THEN RCT2."SumApplied" ELSE 0 END) AS "Mar-26"
FROM 
ORCT R
 INNER JOIN RCT2 ON R."DocEntry" = RCT2."DocNum"
 INNER JOIN OINV I ON RCT2."DocEntry" = I."DocEntry"
 INNER JOIN OCRD C ON R."CardCode" = C."CardCode"
WHERE 
 R."Canceled" = 'N'
 AND YEAR(R."DocDate") = 2025
GROUP BY 
 C."CardCode", C."CardName"
ORDER BY 
 C."CardCode";