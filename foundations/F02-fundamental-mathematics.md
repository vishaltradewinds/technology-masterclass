# F02 — Fundamental Mathematics
VISHAL INFRASYS | Science, Technology, Intelligence & Innovation
Module VI-TM-F02 | Revision 1.1 | 5 December 2026 IST

## Purpose
Learn quantities, arithmetic, units, proportional reasoning, powers, algebra, functions, introductory statistics and probability from first principles. Prerequisite: F01 science and systems. No paid software, hardware purchase or production access required. All examples are hypothetical, not operational or statutory claims.

## 1. Numbers and quantities
Natural numbers count objects (some conventions include zero); whole numbers are nonnegative integers; integers include negative values; rational numbers are ratios of integers with nonzero denominator; irrational numbers such as pi cannot be expressed as such a ratio; real numbers comprise rational and irrational numbers. Complex numbers a + bi, where i squared equals -1, are useful in later electrical and signal engineering.
A quantity includes a number and unit: 25 kg, 25 V and 25 m describe different quantities. Convert compatible units before addition or comparison. 1,250 kg = 1.25 metric tonnes. Mass and volume cannot be equated without an appropriate conversion model such as density.

## 2. Arithmetic
Addition combines quantities; subtraction finds differences; multiplication scales; division partitions or finds a rate. Division by zero is undefined. Example with 12 and 4: 16, 8, 48, 3 respectively. Parentheses, powers, multiplication/division left to right, addition/subtraction left to right: 2 + 3 * 4 = 14; (2 + 3) * 4 = 20.
Lab: choose two numbers, calculate all four operations, and explain units.

## 3. Fractions, decimals and percentages
75/100 = 0.75 = 75%. An illustrative 750 verified records out of 1,000 gives 75% verification rate, not a regulatory determination. A 10% decrease followed by a 10% increase on 200 gives 198, not 200. Always identify denominator and scope.

## 4. Ratio, rate and proportion
Ratio: 1 gateway per 10 sensors. Rate: 60 readings/minute. Unit price: Rs 500/sensor. Proportion: 3/4 valid readings.
Sensor lab: daily readings = sensor count * 86400 / reporting interval in seconds, assuming continuous operation and one reading per interval. 50 sensors at 60 seconds generate 72,000 readings/day. Actual counts may depend on timing boundaries, missing readings, retries and duplication. Storage also depends on record size and overhead. Throughput: 2,400 kg / 6 h = 400 kg/h.

## 5. Powers and roots
2^3 = 8; sqrt(81) = 9. Powers of two: 2^0=1, 2^1=2, 2^2=4, 2^4=16, 2^8=256, 2^10=1024, 2^16=65536, 2^32=4294967296. Eight bits have 256 possible combinations. Linear growth 2n versus exponential growth 2^n: at n=0, 1, 2, 3, 4, 8 the values are 0,2,4,6,8,16 versus 1,2,4,8,16,256. More agents can introduce a quadratic number of pairwise connections (n*(n-1)/2 for undirected pairs), not necessarily exponential communication growth.

## 6. Algebra
A variable can change; a constant is held fixed in a model. An equation asserts equality. Preserve equality through valid operations on both sides. 4x=1000 kg gives x=250 kg; verify by substitution. Inequalities compare quantities. Boolean AND requires both conditions, OR at least one, NOT reverses a condition. An illustrative evidence AND approval rule blocks finalisation when approval is absent; this is not statutory authorisation.

## 7. Functions and graphs
A function assigns one output to each allowed input. Example n(t)=10t readings after t hours, slope 10 readings/hour. Cost model C(n)=500n+2000 rupees, n positive integer sensors. At n=10 total Rs 7,000 and average Rs 700/sensor. Average cost = 500+2000/n. Fixed cost spread illustrates economies of scale under this simple model; actual procurement includes installation, taxes, maintenance and capacity constraints. Draw the straight line from n=0 to n=100 (total cost at zero is Rs 2,000; average undefined at zero).

## 8. Statistics
Readings 28, 30, 35 degrees Celsius: mean 31, median 30, min 28, max 35, range 7. Mean alone hides extremes, missing data and sensor faults. Measurement accuracy and sampling bias need independent checks.

## 9. Probability
Probability of an event is between 0 and 1. For 95 successful observed transmissions in 100 attempts, empirical success fraction = .95, failure fraction = .05. This is an observed frequency, not proof of future probability; consider sample size, dependence and changing conditions.

## 10. Practical exercises (answer before reviewing key)
M01 Convert 2,500 kg to tonnes.
M02 Calculate 8 + 2 * 5 and (8 + 2) * 5.
M03 900 kg recovered of 1,200 kg: percentage?
M04 2,400 kg processed over six hours: mean rate?
M05 Solve 5x=750 kg and check.
M06 n(t)=12t: n(4) and slope with units?
M07 28,30,35 degrees Celsius: mean and range?
M08 Evidence verified but approval absent: AND satisfied?
M09 Why not add 10 kg to 5 L?
M10 200 decreases 10% then increases 10%: final value?
Extension: 20 sensors report every 30 seconds continuously; daily readings? With C(n)=500n+2000, calculate total and average cost of 20 sensors. What does 95/100 successful transmissions establish and not establish?

## Answer key
M01 2.5 t. M02 18 and 50. M03 75%. M04 400 kg/h. M05 150 kg; 5*150=750. M06 48 readings, 12 readings/h. M07 31 degrees Celsius, range 7 degrees Celsius. M08 No. M09 Different dimensions; require a justified model. M10 198. Extension: 57,600 readings/day; Rs 12,000 total, Rs 600 average; observed 95% success does not guarantee future reliability.

## Engineering and commercial application
RupayKg illustrative batch: incoming 1250 kg, recovered 900 kg, residue 350 kg. Recovery 72%; arithmetic mass balance difference zero. This does not prove measurement accuracy or compliance. ARANYA sensor count/rate estimates support capacity planning; assumed costs are not OEM quotations. Verify source data, units, denominators, boundaries and assumptions before a decision.

## References and reuse
MASTER_REGISTER.md F02-A through F02-C contains original foundation notes; archive/Volume_01.extracted.txt contains binary/logic context. This expanded lesson is the detailed F02 learning resource, not a parallel curriculum. Chat arithmetic, percentage, cost and probability widgets are educational simulations; static equations and lab instructions preserve their substance. No external references required for elementary examples.

## Checkpoint
F02 taught; actual learner answers not recorded. Target: at least 8/10 core questions plus explanation of units, assumptions and limitations. Review incorrect answers before advancing to F03 matter, atoms and materials.
