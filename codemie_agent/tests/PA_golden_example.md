# Golden example - validation of PACAUDiagnostics.pdf (PA)

Expected result for testing the agent: upload PACAUDiagnostics.pdf and compare the agent's report with this document. Not part of the data source. State: PA. Worksheet printed 2026-11-16, policy 5815191015, `Eff. Date of Rates 10/01/2026`, 55 pages.
All numbers below were recomputed by script from the worksheet text.

## Summary
| Item | Result |
|---|---|
| Coverage blocks | 66 (8 common coverages, 1 additional provision, 46 vehicle coverages on 4 vehicles, 11 dealer/garage coverages on 2 locations) |
| Rating algorithm runs / steps | 70 runs, 542 steps |
| L1 arithmetic | 426 of 426 calculated steps correct (half-up rounding). 116 other steps are moves, special calculations and checks |
| L1 operand references | 5 operands differ from the Factors list: 4 = known pattern K2, 1 = known pattern K3 |
| L2 algorithm structure | 49 executed algorithms compared with the PA workbooks: 18 match, 6 match an indirect reference (ATV/Golf sheet), 11 differ, 14 have no workbook algorithm |
| L3 LCM | 62 of 66 LCM factors equal the Proposed LCM of the PA table; 4 have no row in the table (Towing x2, Trailer Interchange x2) |
| L4 factor values | All 38 base values checked: 17 territory loss costs and 17 other base values equal the tables; 4 Garagekeepers values equal the Rule 255 tables by interpolation (VERIFY). ILF, fleet, primary and deductible factors spot-checked; remaining factors not checked |
| L5 premiums and totals | All totals reconcile; 1 coverage premium explained only by a minimum premium (K4) |
| Overall | PASS WITH WARNINGS |

## Findings
| Severity | Level | Where | Step | Expected | Actual | Note |
|---|---|---|---|---|---|---|
| WARNING | L2 | 11 algorithms (see L2 table) | various | Steps as in PA workbook | Steps differ | Rounding, operand or operator differs between system and workbook; which side is right is not confirmed |
| WARNING | K1 | All vehicle and common coverage blocks | RMF step | RMF > 0 | RMF = 0.000000 | Premium becomes 0, then MINRAT returns 1.00 -> $1.00 per coverage. Dealer/garage blocks have RMF 1.00000 |
| INFO | L1 / K2 | Veh #1 Truck Light / LIABILITY, run 1 | #20 | Factor # 2 (INCR LIAB LMT) = 1.640000 | 0.780000 used | Run 2 uses 1.640000 |
| INFO | L1 / K2 | Veh #2 PPT / LIABILITY, run 1 | #70 | Factor # 8 = 1.690000 | 0.780000 used | Run 2 uses 1.690000 |
| INFO | L1 / K2 | Veh #3 Public / LIABILITY, run 1 | #20 | Factor # 3 = 1.690000 | 0.780000 used | Run 2 uses 1.690000 |
| INFO | L1 / K2 | Veh #4 Special Truck Heavy / LIABILITY, run 1 | #20 | Factor # 2 = 1.690000 | 0.780000 used | Run 2 uses 1.690000 |
| INFO | L1 / K3 | Additional Provisions / Dealers Collision (LC99A3RC.DCL) | #390 | Factor # 36 = 0.000000 in list | 1.250000 used | Equals `RESULT = 1.250000` of step #140 SPECIAL CALCULATION(ADJFACEXC), written by an unprinted Update step |
| VERIFY | L3 | Veh #1 and Veh #2 / TOWING | TOWDEP | No Towing row in LCM table (overall default 1.555) | 1.345000 | Same value as COLL/OTC |
| VERIFY | L3 | Common Coverage TRAILER INTERCHANGE / OTC and COLLISION | TLROTCDEP, TLRCOLDEP | No row in LCM table (overall default 1.555) | 1.345000 | Same value as COLL/OTC |
| VERIFY | L5 / K4 | Loc #1 NON-FRANCHISED DEALER / LIABILITY | TO (PRM) | Premium = PRM value 0.000000 | $1,530.00 | Rate 695.356 x RMF 1.0 -> Mod Rate 764.892; 2 x 764.892 = 1,529.78 -> $1,530. Minimum premium rule assumed |

## L2 - Algorithm comparison with PA workbooks
| Algorithm | Rating Control File | Used for | Reference | Status | Differences |
|---|---|---|---|---|---|
| PA-ALG-001 | LC998QRC.CDL | Common Coverage: DRIVE OTHER CAR / LIABILITY | PA-REF-022 | MATCH |  |
| PA-ALG-002 | LC3782RC.CDU | Common Coverage: DRIVE OTHER CAR / UNINSURED |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-003 | LC9932RC.CDV | Common Coverage: DRIVE OTHER CAR / UNDERINSURED |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-004 | PI9911RC.CDO | Common Coverage: DRIVE OTHER CAR / OTC |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-005 | PI9911RC.CDC | Common Coverage: DRIVE OTHER CAR / COLLISION |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-006 | LC998QRC.CN1 | Common Coverage: NON-OWNED / LIABILITY | PA-REF-073 | DIFFERS FROM WORKBOOK | step 10: ROUND workbook 3 vs worksheet NONE ; step 40: ROUND workbook 3 vs worksheet 0 ; factor name: step 20: "DEDUCTIBLE" vs "LIAB DED FACTOR" (LIADED) |
| PA-ALG-007 | LC9968RC.TIP | Common Coverage: TRAILER INTERCHANGE / OTC |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-008 | LC9968RC.TIL | Common Coverage: TRAILER INTERCHANGE / COLLISION |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-009 | LC99A3RC.DCL | Additional Provisions:  / Over | PA-REF-012 | MATCH |  |
| PA-ALG-010 | LC998QRC.TKL | Vehicle: Truck Light / LIABILITY (run 1 of 2) | PA-REF-063 | MATCH |  |
| PA-ALG-011 | LC374ERC.CUM | Vehicle: Truck Light / UNINSURED |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-012 | LC375GRC.CUI | Vehicle: Truck Light / UNDERINSURED |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-013 | LC378QRC.TNF | Vehicle: Truck Light / 1ST PARTY BENEFITS | PA-REF-066 | MATCH |  |
| PA-ALG-014 | LC3730RC.MEX | Vehicle: Truck Light / MED EXPENSE BENEFITS | PA-REF-048 | MATCH (indirect reference) |  |
| PA-ALG-015 | LC3730RC.AWL | Vehicle: Truck Light / WORK LOSS BENEFITS | PA-REF-049 | MATCH (indirect reference) |  |
| PA-ALG-016 | LC3730RC.AFE | Vehicle: Truck Light / FUNERAL EXPENSE BENEFITS | PA-REF-050 | MATCH (indirect reference) |  |
| PA-ALG-017 | LC3730RC.AAD | Vehicle: Truck Light / ACCIDENTAL DEATH BENEFITS | PA-REF-051 | MATCH (indirect reference) |  |
| PA-ALG-018 | LC378QRC.EXM | Vehicle: Truck Light / EXTRA MED BENEFITS | PA-REF-067 | MATCH |  |
| PA-ALG-019 | LC998QRC.TPO | Vehicle: Truck Light / OTC | PA-REF-064 | MATCH |  |
| PA-ALG-020 | LC998QRC.TPL | Vehicle: Truck Light / COLLISION | PA-REF-065 | MATCH |  |
| PA-ALG-021 | PI9910RC.TOW | Vehicle: Truck Light / TOWING | PA-REF-056 | MATCH (indirect reference) |  |
| PA-ALG-022 | LC998QRC.PLI | Vehicle: PPT / LIABILITY (run 1 of 2) | PA-REF-024 | MATCH |  |
| PA-ALG-023 | LC99A0RC.CUM | Vehicle: PPT / UNINSURED |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-024 | LC37A0RC.CUI | Vehicle: PPT / UNDERINSURED | PA-REF-046 | MATCH (indirect reference) |  |
| PA-ALG-025 | LC378QRC.PNF | Vehicle: PPT / 1ST PARTY BENEFITS | PA-REF-027 | MATCH |  |
| PA-ALG-026 | LC998QRC.POT | Vehicle: PPT / OTC | PA-REF-025 | MATCH |  |
| PA-ALG-027 | LC998QRC.PCL | Vehicle: PPT / COLLISION | PA-REF-026 | MATCH |  |
| PA-ALG-028 | LC378QRC.BLI | Vehicle: Public / LIABILITY (run 1 of 2) | PA-REF-029 | DIFFERS FROM WORKBOOK | step 110: workbook moves Step 110 TO PRM; worksheet Move Step 100 TO PRM ; factor name: step 20: "DEDUCTIBLE" vs "LIA DED FAC" (LIADED) |
| PA-ALG-029 | LC378QRC.BNF | Vehicle: Public / 1ST PARTY BENEFITS | PA-REF-032 | MATCH |  |
| PA-ALG-030 | LC3730RC.BEX | Vehicle: Public / MED EXPENSE BENEFITS |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-031 | LC3730RC.BWL | Vehicle: Public / WORK LOSS BENEFITS |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-032 | LC3730RC.BFE | Vehicle: Public / FUNERAL EXPENSE BENEFITS |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-033 | LC3730RC.BDB | Vehicle: Public / ACCIDENTAL DEATH BENEFITS |  | NO PA WORKBOOK ALGORITHM |  |
| PA-ALG-034 | LC378QRC.BXM | Vehicle: Public / EXTRA MED BENEFITS | PA-REF-033 | MATCH |  |
| PA-ALG-035 | LC998QRC.BOT | Vehicle: Public / OTC | PA-REF-030 | DIFFERS FROM WORKBOOK | step 20: ROUND workbook NONE vs worksheet 3 |
| PA-ALG-036 | LC998QRC.BCL | Vehicle: Public / COLLISION | PA-REF-031 | DIFFERS FROM WORKBOOK | step 30: operator workbook MUL vs worksheet + ; step 110: in worksheet only (Move 100 TO PRM) |
| PA-ALG-037 | LC999QRC.SLI | Vehicle: Special Truck Heavy / LIABILITY (run 1 of 2) | PA-REF-035 | MATCH |  |
| PA-ALG-038 | LC378QRC.SNF | Vehicle: Special Truck Heavy / 1ST PARTY BENEFITS | PA-REF-042 | MATCH |  |
| PA-ALG-039 | LC998QRC.STO | Vehicle: Special Truck Heavy / OTC | PA-REF-038 | DIFFERS FROM WORKBOOK | step 60: in worksheet only (Calculate 50 x OTC RMF) ; step 70: workbook Calculate; worksheet Special ; step 80: workbook SPECIAL MINRAT; worksheet Move TO ; step 90: in workbook only (Calculate 80 TO PRM) ; factor name: step 10: "OTC LOSS COST" vs "OTC BASE RATE" (OTCBRT) |
| PA-ALG-040 | LC998QRC.SCL | Vehicle: Special Truck Heavy / COLLISION | PA-REF-041 | MATCH |  |
| PA-ALG-041 | LC998QRC.DLL | Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER / LIABILITY | PA-REF-001 | DIFFERS FROM WORKBOOK | step 325: ROUND workbook NONE vs worksheet 3 ; step 335: in workbook only (Calculate 330 MUL Leas Rent Prem Liab Fac) ; step 350 operand 1: workbook Step 335; worksheet step 330 |
| PA-ALG-042 | LC378QRC.GNF | Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER / 1ST PARTY BENEFITS | PA-REF-003 | MATCH |  |
| PA-ALG-043 | LC378QRC.MEX | Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER / MED EXPENSE BENEFITS | PA-REF-005 | DIFFERS FROM WORKBOOK | step 80: ROUND workbook 5 vs worksheet 3 ; step 130 operand 1: workbook Step 130; worksheet step 120 |
| PA-ALG-044 | LC378QRC.AWL | Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER / WORK LOSS BENEFITS | PA-REF-006 | DIFFERS FROM WORKBOOK | step 80: ROUND workbook 5 vs worksheet 3 ; step 130 operand 1: workbook Step 130; worksheet step 120 |
| PA-ALG-045 | LC378QRC.AFE | Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER / FUNERAL EXPENSE BENEFITS | PA-REF-007 | DIFFERS FROM WORKBOOK | step 80: ROUND workbook 5 vs worksheet 3 ; step 130 operand 1: workbook Step 130; worksheet step 120 |
| PA-ALG-046 | LC378QRC.AAD | Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER / ACCIDENTAL DEATH BENEFITS | PA-REF-008 | DIFFERS FROM WORKBOOK | step 80: ROUND workbook 5 vs worksheet 3 ; step 130 operand 1: workbook Step 130; worksheet step 120 |
| PA-ALG-047 | LC378QRC.DXM | Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER / EXTRA MED BENEFITS | PA-REF-009 | DIFFERS FROM WORKBOOK | step 20 operand 1: workbook Factor 10; worksheet step 10 |
| PA-ALG-048 | LC998QRC.DGO | Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER / GARAGEKEEPERS OTC | PA-REF-013 | MATCH |  |
| PA-ALG-049 | LC9968RC.DGC | Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER / GARAGEKEEPERS COLLISION |  | NO PA WORKBOOK ALGORITHM |  |

## L3 - LCM check detail
| Unit | Coverage | Match code | Value in worksheet | LCM table coverage | Proposed LCM | Result |
|---|---|---|---|---|---|---|
| Common Coverage: DRIVE OTHER CAR | LIABILITY | DOCLIADEP | 1.555000 | BI/PD | 1.555 | MATCH (Proposed) |
| Common Coverage: DRIVE OTHER CAR | UNINSURED | DOCUMXDEP | 2.316000 | UM/UIM | 2.316 | MATCH (Proposed) |
| Common Coverage: DRIVE OTHER CAR | UNDERINSURED | DOCUIMDEP | 2.316000 | UM/UIM | 2.316 | MATCH (Proposed) |
| Common Coverage: DRIVE OTHER CAR | OTC | DOCOTCDEP | 1.345000 | OTC | 1.345 | MATCH (Proposed) |
| Common Coverage: DRIVE OTHER CAR | COLLISION | DOCCOLDEP | 1.345000 | COLL | 1.345 | MATCH (Proposed) |
| Common Coverage: NON-OWNED | LIABILITY | NONOWNDEP | 3.759000 | Non-Owned Liability | 3.759 | MATCH (Proposed) |
| Common Coverage: TRAILER INTERCHANGE | OTC | TLROTCDEP | 1.345000 | no Trailer Interchange row - verify |  | NO ROW - verify |
| Common Coverage: TRAILER INTERCHANGE | COLLISION | TLRCOLDEP | 1.345000 | no Trailer Interchange row - verify |  | NO ROW - verify |
| Additional Provisions:  | Over | DCLDEP | 1.345000 | Dealers Collision | 1.345 | MATCH (Proposed) |
| Vehicle: Truck Light | LIABILITY | LIADEP | 1.555000 | BI/PD | 1.555 | MATCH (Proposed) |
| Vehicle: Truck Light | UNINSURED | UMXDEP | 2.316000 | UM/UIM | 2.316 | MATCH (Proposed) |
| Vehicle: Truck Light | UNDERINSURED | UIMDEP | 2.316000 | UM/UIM | 2.316 | MATCH (Proposed) |
| Vehicle: Truck Light | 1ST PARTY BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Truck Light | MED EXPENSE BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Truck Light | WORK LOSS BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Truck Light | FUNERAL EXPENSE BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Truck Light | ACCIDENTAL DEATH BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Truck Light | EXTRA MED BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Truck Light | OTC | OTCDEP | 1.345000 | OTC | 1.345 | MATCH (Proposed) |
| Vehicle: Truck Light | COLLISION | COLDEP | 1.345000 | COLL | 1.345 | MATCH (Proposed) |
| Vehicle: Truck Light | TOWING | TOWDEP | 1.345000 | no Towing row in LCM table - verify |  | NO ROW - verify |
| Vehicle: PPT | LIABILITY | LIADEP | 1.555000 | BI/PD | 1.555 | MATCH (Proposed) |
| Vehicle: PPT | UNINSURED | UMXDEP | 2.316000 | UM/UIM | 2.316 | MATCH (Proposed) |
| Vehicle: PPT | UNDERINSURED | UIMDEP | 2.316000 | UM/UIM | 2.316 | MATCH (Proposed) |
| Vehicle: PPT | 1ST PARTY BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: PPT | MED EXPENSE BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: PPT | WORK LOSS BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: PPT | FUNERAL EXPENSE BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: PPT | ACCIDENTAL DEATH BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: PPT | EXTRA MED BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: PPT | OTC | OTCDEP | 1.345000 | OTC | 1.345 | MATCH (Proposed) |
| Vehicle: PPT | COLLISION | COLDEP | 1.345000 | COLL | 1.345 | MATCH (Proposed) |
| Vehicle: PPT | TOWING | TOWDEP | 1.345000 | no Towing row in LCM table - verify |  | NO ROW - verify |
| Vehicle: Public | LIABILITY | LIADEP | 1.555000 | BI/PD | 1.555 | MATCH (Proposed) |
| Vehicle: Public | UNINSURED | UMXDEP | 2.316000 | UM/UIM | 2.316 | MATCH (Proposed) |
| Vehicle: Public | UNDERINSURED | UIMDEP | 2.316000 | UM/UIM | 2.316 | MATCH (Proposed) |
| Vehicle: Public | 1ST PARTY BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Public | MED EXPENSE BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Public | WORK LOSS BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Public | FUNERAL EXPENSE BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Public | ACCIDENTAL DEATH BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Public | EXTRA MED BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Public | OTC | OTCDEP | 1.345000 | OTC | 1.345 | MATCH (Proposed) |
| Vehicle: Public | COLLISION | COLDEP | 1.345000 | COLL | 1.345 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | LIABILITY | LIADEP | 1.555000 | BI/PD | 1.555 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | UNINSURED | UMXDEP | 2.316000 | UM/UIM | 2.316 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | UNDERINSURED | UIMDEP | 2.316000 | UM/UIM | 2.316 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | 1ST PARTY BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | MED EXPENSE BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | WORK LOSS BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | FUNERAL EXPENSE BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | ACCIDENTAL DEATH BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | EXTRA MED BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | OTC | OTCDEP | 1.345000 | OTC | 1.345 | MATCH (Proposed) |
| Vehicle: Special Truck Heavy | COLLISION | COLDEP | 1.345000 | COLL | 1.345 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER | LIABILITY | LIADEP | 1.555000 | BI/PD | 1.555 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER | 1ST PARTY BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER | MED EXPENSE BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER | WORK LOSS BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER | FUNERAL EXPENSE BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER | ACCIDENTAL DEATH BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER | EXTRA MED BENEFITS | PIPDEP | 2.210000 | PIP | 2.21 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER | GARAGEKEEPERS OTC | OTCDEP | 1.345000 | Garagekeepers OTC | 1.345 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: NON-FRANCHISED DEALER | GARAGEKEEPERS COLLISION | COLDEP | 1.345000 | Garagekeepers COLL | 1.345 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: STORAGE GARAGES & PUBLIC PARKING PLACES | GARAGEKEEPERS OTC | OTCDEP | 1.345000 | Garagekeepers OTC | 1.345 | MATCH (Proposed) |
| Auto Dealers / Non-Dealers: STORAGE GARAGES & PUBLIC PARKING PLACES | GARAGEKEEPERS COLLISION | COLDEP | 1.345000 | Garagekeepers COLL | 1.345 | MATCH (Proposed) |

## L4 - Factor value checks
### Territory base loss costs (LI-CA-2024-264)
| Unit | Coverage | Factor | Match code | Value | Territory | Table row found |
|---|---|---|---|---|---|---|
| Veh #1 - 2020 CHEVROLET Truck Ligh | LIABILITY | LIA LOSS COST | LIABRT | 356.000000 | 147 | Trucks, Tractors and Trailer / Liability |
| Veh #1 - 2020 CHEVROLET Truck Ligh | 1ST | PIP LOSS COST | PIPBRT | 3.000000 | 147 | Trucks, Tractors and Trailer / Basic First Party Benefits - Covered By  |
| Veh #1 - 2020 CHEVROLET Truck Ligh | OTC | OTC LOSS COST | OTCBRT | 112.000000 | 147 | Trucks, Tractors and Trailer / Comprehensive |
| Veh #1 - 2020 CHEVROLET Truck Ligh | COLLISION | COLL LOSS COST | COLBRT | 518.000000 | 147 | Trucks, Tractors and Trailer / Collision ($500 deductible) |
| Veh #2 - 2023 ACURA PPT | LIABILITY | LIAB LOSS COST | LIABRT | 346.000000 | 125 | Private Passenger Types / Liability |
| Veh #2 - 2023 ACURA PPT | 1ST | PIP LOSS COST | PIPBRT | 8.000000 | 125 | Private Passenger Types / Basic First Party Benefits - Not Princip |
| Veh #2 - 2023 ACURA PPT | OTC | OTC LOSS COST | OTCBRTNEW | 121.000000 | 125 | Private Passenger Types / Comprehensive |
| Veh #2 - 2023 ACURA PPT | COLLISION | COLL LOSS COST | COLBRT | 446.000000 | 125 | Private Passenger Types / Collision ($500 deductible) |
| Veh #3 - 2019 AMC Public | LIABILITY | LIA LOSS COST | LIABRT | 1226.000000 | 125 | Public Auto - Taxicabs and L / Liability |
| Veh #3 - 2019 AMC Public | OTC | OTC LOSS COST | OTCBRT | 161.000000 | 125 | Public Auto - Taxicabs and L / Comprehensive |
| Veh #3 - 2019 AMC Public | COLLISION | COLL LOSS COST | COLBRT | 1130.000000 | 125 | Public Auto - Taxicabs and L / Collision ($500 deductible) |
| Veh #4 - 2018 AMERICAN Special Tru | LIABILITY | LIA LOSS COST | LIABRT | 305.000000 | 125 | Trucks, Tractors and Trailer / Liability |
| Veh #4 - 2018 AMERICAN Special Tru | 1ST | PIP LOSS COST | PIPBRT | 2.000000 | 125 | Trucks, Tractors and Trailer / Basic First Party Benefits - Covered By  |
| Veh #4 - 2018 AMERICAN Special Tru | OTC | OTC BASE RATE | OTCBRT | 106.000000 | 125 | Trucks, Tractors and Trailer / Comprehensive |
| Veh #4 - 2018 AMERICAN Special Tru | COLLISION | COLL LOSS COST | COLBRT | 502.000000 | 125 | Trucks, Tractors and Trailer / Collision ($500 deductible) |
| Loc #1 - NON-FRANCHISED DEALER | LIABILITY | LIA LOSS COST | LIABRTDLR | 270.000000 | 125 | Auto Dealers / Liability |
| Loc #1 - NON-FRANCHISED DEALER | 1ST | PIP BASE RATE | PIPBRT | 5.000000 | 125 | Auto Dealers / Basic First Party Benefits - All Autos |

### Other base values
| Units | Factor | Match code | Value | Table | Row / column | Result |
|---|---|---|---|---|---|---|
| All 4 vehicles, Loc #1 | WORK LOSS BASE | WLBBRT | 3.780000 | 293.C.1.(LC) (PA) | Work Loss Benefits $1,000/5,000 = 3.78; worksheet limit 1000/5000 | OK |
| All 4 vehicles, Loc #1 | ACC DEATH BASE | ADBBRT | 2.520000 | 293.C.1.(LC) (PA) | Accidental Death Benefits $5,000 = 2.52; worksheet limit 5000 | OK |
| All 4 vehicles, Loc #1 | EMBC LOSS COST | EMBBRT | 2.520000 | 293.F.4.a.(LC) (PA) | Limit $100,000, column Covered By Workers' Compensation = 2.52; worksheet `Extra Med Benefits Type COV BY WORK COMP`, limit 100000 | OK. Note: the other column (Not Principally Operated By Employees) is 7.56; the system uses the policy-level type for every vehicle |
| Veh #1, Veh #2 / TOWING | TOWING BASE | TOWBRT | 0.500000 | 317.B.(LC) (multistate) | Per-disablement limit $50 = .50; worksheet Towing Limit 50 | OK |
| Loc #1, Loc #2 / GARAGEKEEPERS | OTC BASE, COL BASE | OTCBRT, COLBRT | 37, 26, 33 | Rule 255 Garagekeepers tables (PA loss cost pages, LI-CA-2022-198) | Limit 20,000 lies between rows 18,000 and 22,500: Comprehensive Legal Liability 34..41 -> 37; Collision Legal Liability $500 ded. 24..28 -> 26; $250 ded. 31..36 -> 33 | VERIFY - equal by linear interpolation, which is inferred, not documented |

### Rating factors spot-checked
| Unit | Factor | Value | Table | Row / column | Result |
|---|---|---|---|---|---|
| Veh #1 Truck Light / LIABILITY | INCR LIAB LMT (LIAILF) | 1.640000 | 300.B | CSL 1,000 / 1. Light And Medium Trucks = 1.64 | OK |
| Veh #2 PPT, Veh #3 Public, Veh #4 Special Truck / LIABILITY | Increased limit factor | 1.690000 | 300.B | CSL 1,000 / 5. All Other Risks = 1.69 | OK |
| All four vehicles / LIABILITY run 1 | Increased limit factor | 0.780000 | 300.B | CSL 35 / columns 1 and 5 = 0.78 | Explains K2: run 1 uses the $35,000 limit factor |
| Veh #1 Truck Light / LIABILITY | FLEET FACTOR (LIAFLEFAC004) | 1.030000 | 222.B.1.a | 3 to 4 vehicles / Light Trucks = 1.03 | OK, assuming 4 self-propelled vehicles on the policy |
| Veh #1 Truck Light / LIABILITY | PRIM LIA FAC (LIAFAC001) | 1.000000 | 223.B | Light Trucks, Local, Service, class 011-- and 014-- (worksheet class 01421) / Liability = 1.00 | OK |
| Veh #1 Truck Light / LIABILITY | DEDUCTIBLE (LIADED) | 0.000000 | 298.A.2 | None = 0.000 | OK |

## L5 - Totals
| Total | Printed | Recomputed | Result |
|---|---|---|---|
| TOTAL VEHICLE #1 PREMIUM | $5.00 | $5.00 (sum of coverage premiums) | OK |
| TOTAL VEHICLE #2 PREMIUM | $5.00 | $5.00 (sum of coverage premiums) | OK |
| TOTAL VEHICLE #3 PREMIUM | $4.00 | $4.00 (sum of coverage premiums) | OK |
| TOTAL VEHICLE #4 PREMIUM | $5.00 | $5.00 (sum of coverage premiums) | OK |
| TOTAL VEHICLES PREMIUM | $19.00 | $19.00 | OK |
| TOTAL LOCATION PREMIUM (Loc #1) | $1,612.00 | $1,612.00 | OK |
| TOTAL LOCATION PREMIUM (Loc #2) | $87.00 | $87.00 | OK |
| TOTAL AUTO DEALERS AND NON DEALERS PREMIUM | $1,699.00 | $1,699.00 | OK |
| TOTAL ADDITIONAL CHARGES | $3.00 | $3.00 (terrorism charges) | OK |
| TOTAL COMMERCIAL AUTOMOBILE PREMIUM | $21,721.00 | $21,721.00 (common 0 + provisions 0 + vehicles + dealers + additional coverage 20,000 + charges) | OK |

## Block inventory
| Section | Unit | Coverage | Rating Control File | Algorithm | Runs | Steps | Premium |
|---|---|---|---|---|---|---|---|
| Common Coverages | DRIVE OTHER CAR | LIABILITY | LC998QRC.CDL | PA-ALG-001 | 1 | 7 | Included |
| Common Coverages | DRIVE OTHER CAR | UNINSURED | LC3782RC.CDU | PA-ALG-002 | 1 | 7 | Included |
| Common Coverages | DRIVE OTHER CAR | UNDERINSURED | LC9932RC.CDV | PA-ALG-003 | 1 | 5 | Included |
| Common Coverages | DRIVE OTHER CAR | OTC | PI9911RC.CDO | PA-ALG-004 | 1 | 6 | $0.00 |
| Common Coverages | DRIVE OTHER CAR | COLLISION | PI9911RC.CDC | PA-ALG-005 | 1 | 6 | $0.00 |
| Common Coverages | NON-OWNED | LIABILITY | LC998QRC.CN1 | PA-ALG-006 | 1 | 6 | Included |
| Common Coverages | TRAILER INTERCHANGE | OTC | LC9968RC.TIP | PA-ALG-007 | 1 | 7 | $0.00 |
| Common Coverages | TRAILER INTERCHANGE | COLLISION | LC9968RC.TIL | PA-ALG-008 | 1 | 7 | $0.00 |
| Additional Provisions |  | Over | LC99A3RC.DCL | PA-ALG-009 | 1 | 32 | Included |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | LIABILITY | LC998QRC.TKL | PA-ALG-010 | 2 | 26 | $1.00 |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | UNINSURED | LC374ERC.CUM | PA-ALG-011 | 1 | 5 | Included |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | UNDERINSURED | LC375GRC.CUI | PA-ALG-012 | 1 | 4 | Included |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | 1ST PARTY BENEFITS | LC378QRC.TNF | PA-ALG-013 | 1 | 6 | $1.00 |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | MED EXPENSE BENEFITS | LC3730RC.MEX | PA-ALG-014 | 1 | 3 | Included |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | WORK LOSS BENEFITS | LC3730RC.AWL | PA-ALG-015 | 1 | 3 | Included |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | FUNERAL EXPENSE BENEFITS | LC3730RC.AFE | PA-ALG-016 | 1 | 3 | Included |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | ACCIDENTAL DEATH BENEFITS | LC3730RC.AAD | PA-ALG-017 | 1 | 3 | Included |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | EXTRA MED BENEFITS | LC378QRC.EXM | PA-ALG-018 | 1 | 5 | $1.00 |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | OTC | LC998QRC.TPO | PA-ALG-019 | 1 | 14 | $1.00 |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | COLLISION | LC998QRC.TPL | PA-ALG-020 | 1 | 15 | $1.00 |
| Vehicles | Veh #1 - 2020 CHEVROLET Truck Light | TOWING | PI9910RC.TOW | PA-ALG-021 | 1 | 3 | Included |
| Vehicles | Veh #2 - 2023 ACURA PPT | LIABILITY | LC998QRC.PLI | PA-ALG-022 | 2 | 24 | $1.00 |
| Vehicles | Veh #2 - 2023 ACURA PPT | UNINSURED | LC99A0RC.CUM | PA-ALG-023 | 1 | 4 | Included |
| Vehicles | Veh #2 - 2023 ACURA PPT | UNDERINSURED | LC37A0RC.CUI | PA-ALG-024 | 1 | 3 | Included |
| Vehicles | Veh #2 - 2023 ACURA PPT | 1ST PARTY BENEFITS | LC378QRC.PNF | PA-ALG-025 | 1 | 6 | $1.00 |
| Vehicles | Veh #2 - 2023 ACURA PPT | MED EXPENSE BENEFITS | LC3730RC.MEX | PA-ALG-014 | 1 | 3 | Included |
| Vehicles | Veh #2 - 2023 ACURA PPT | WORK LOSS BENEFITS | LC3730RC.AWL | PA-ALG-015 | 1 | 3 | Included |
| Vehicles | Veh #2 - 2023 ACURA PPT | FUNERAL EXPENSE BENEFITS | LC3730RC.AFE | PA-ALG-016 | 1 | 3 | Included |
| Vehicles | Veh #2 - 2023 ACURA PPT | ACCIDENTAL DEATH BENEFITS | LC3730RC.AAD | PA-ALG-017 | 1 | 3 | Included |
| Vehicles | Veh #2 - 2023 ACURA PPT | EXTRA MED BENEFITS | LC378QRC.EXM | PA-ALG-018 | 1 | 5 | $1.00 |
| Vehicles | Veh #2 - 2023 ACURA PPT | OTC | LC998QRC.POT | PA-ALG-026 | 1 | 12 | $1.00 |
| Vehicles | Veh #2 - 2023 ACURA PPT | COLLISION | LC998QRC.PCL | PA-ALG-027 | 1 | 12 | $1.00 |
| Vehicles | Veh #2 - 2023 ACURA PPT | TOWING | PI9910RC.TOW | PA-ALG-021 | 1 | 3 | Included |
| Vehicles | Veh #3 - 2019 AMC Public | LIABILITY | LC378QRC.BLI | PA-ALG-028 | 2 | 22 | Included |
| Vehicles | Veh #3 - 2019 AMC Public | UNINSURED | LC99A0RC.CUM | PA-ALG-023 | 1 | 4 | Included |
| Vehicles | Veh #3 - 2019 AMC Public | UNDERINSURED | LC37A0RC.CUI | PA-ALG-024 | 1 | 3 | Included |
| Vehicles | Veh #3 - 2019 AMC Public | 1ST PARTY BENEFITS | LC378QRC.BNF | PA-ALG-029 | 1 | 8 | $1.00 |
| Vehicles | Veh #3 - 2019 AMC Public | MED EXPENSE BENEFITS | LC3730RC.BEX | PA-ALG-030 | 1 | 4 | Included |
| Vehicles | Veh #3 - 2019 AMC Public | WORK LOSS BENEFITS | LC3730RC.BWL | PA-ALG-031 | 1 | 4 | Included |
| Vehicles | Veh #3 - 2019 AMC Public | FUNERAL EXPENSE BENEFITS | LC3730RC.BFE | PA-ALG-032 | 1 | 4 | Included |
| Vehicles | Veh #3 - 2019 AMC Public | ACCIDENTAL DEATH BENEFITS | LC3730RC.BDB | PA-ALG-033 | 1 | 4 | Included |
| Vehicles | Veh #3 - 2019 AMC Public | EXTRA MED BENEFITS | LC378QRC.BXM | PA-ALG-034 | 1 | 5 | $1.00 |
| Vehicles | Veh #3 - 2019 AMC Public | OTC | LC998QRC.BOT | PA-ALG-035 | 1 | 12 | $1.00 |
| Vehicles | Veh #3 - 2019 AMC Public | COLLISION | LC998QRC.BCL | PA-ALG-036 | 1 | 12 | $1.00 |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | LIABILITY | LC999QRC.SLI | PA-ALG-037 | 2 | 18 | $1.00 |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | UNINSURED | LC99A0RC.CUM | PA-ALG-023 | 1 | 4 | Included |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | UNDERINSURED | LC37A0RC.CUI | PA-ALG-024 | 1 | 3 | Included |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | 1ST PARTY BENEFITS | LC378QRC.SNF | PA-ALG-038 | 1 | 5 | $1.00 |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | MED EXPENSE BENEFITS | LC3730RC.MEX | PA-ALG-014 | 1 | 3 | Included |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | WORK LOSS BENEFITS | LC3730RC.AWL | PA-ALG-015 | 1 | 3 | Included |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | FUNERAL EXPENSE BENEFITS | LC3730RC.AFE | PA-ALG-016 | 1 | 3 | Included |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | ACCIDENTAL DEATH BENEFITS | LC3730RC.AAD | PA-ALG-017 | 1 | 3 | Included |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | EXTRA MED BENEFITS | LC378QRC.EXM | PA-ALG-018 | 1 | 5 | $1.00 |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | OTC | LC998QRC.STO | PA-ALG-039 | 1 | 8 | $1.00 |
| Vehicles | Veh #4 - 2018 AMERICAN Special Truck Heavy | COLLISION | LC998QRC.SCL | PA-ALG-040 | 1 | 8 | $1.00 |
| Auto Dealers And Non Dealers | Loc #1 - NON-FRANCHISED DEALER | LIABILITY | LC998QRC.DLL | PA-ALG-041 | 1 | 31 | $1,530.00 |
| Auto Dealers And Non Dealers | Loc #1 - NON-FRANCHISED DEALER | 1ST PARTY BENEFITS | LC378QRC.GNF | PA-ALG-042 | 1 | 18 | Included |
| Auto Dealers And Non Dealers | Loc #1 - NON-FRANCHISED DEALER | MED EXPENSE BENEFITS | LC378QRC.MEX | PA-ALG-043 | 1 | 15 | Included |
| Auto Dealers And Non Dealers | Loc #1 - NON-FRANCHISED DEALER | WORK LOSS BENEFITS | LC378QRC.AWL | PA-ALG-044 | 1 | 15 | Included |
| Auto Dealers And Non Dealers | Loc #1 - NON-FRANCHISED DEALER | FUNERAL EXPENSE BENEFITS | LC378QRC.AFE | PA-ALG-045 | 1 | 15 | Included |
| Auto Dealers And Non Dealers | Loc #1 - NON-FRANCHISED DEALER | ACCIDENTAL DEATH BENEFITS | LC378QRC.AAD | PA-ALG-046 | 1 | 15 | Included |
| Auto Dealers And Non Dealers | Loc #1 - NON-FRANCHISED DEALER | EXTRA MED BENEFITS | LC378QRC.DXM | PA-ALG-047 | 1 | 16 | Included |
| Auto Dealers And Non Dealers | Loc #1 - NON-FRANCHISED DEALER | GARAGEKEEPERS OTC | LC998QRC.DGO | PA-ALG-048 | 1 | 5 | $47.00 |
| Auto Dealers And Non Dealers | Loc #1 - NON-FRANCHISED DEALER | GARAGEKEEPERS COLLISION | LC9968RC.DGC | PA-ALG-049 | 1 | 4 | $35.00 |
| Auto Dealers And Non Dealers | Loc #2 - STORAGE GARAGES & PUBLIC PARKING PLACES | GARAGEKEEPERS OTC | LC998QRC.DGO | PA-ALG-048 | 1 | 5 | $43.00 |
| Auto Dealers And Non Dealers | Loc #2 - STORAGE GARAGES & PUBLIC PARKING PLACES | GARAGEKEEPERS COLLISION | LC9968RC.DGC | PA-ALG-049 | 1 | 4 | $44.00 |
