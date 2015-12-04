# Seasonality tests

JD+ contains several seasonality tests. Most of them are implemented in the package _ec.satoolkit.diagnostics_.  We shortly describe below the most important of them and we provide code explaining the way they should be used. 

The _**CombinedSeasonalityTest**_ implements the test developed in X12-Arima for detecting the presence of a significant seasonality. It uses information coming from a seasonal adjustment. 

The test is applied on the _SI ratio_, taking into account the mode of the seasonal decomposition (additive or multiplicative). In X12-Arima, the test is typically applied on the table **_D8_**. In other methods (Tramo-Seats...), you should use roughly corresponding information (sum of the seasonal and irregular components, without deterministic effects). Default implementations of seasonal adjustment methods should provide the _SI ratio_ by means of the _**si_cmp**_ key.

``` java
    // Create/get the ts (for example...)
    TsData input = Data.P;
    // Using a pre-defined specification
    X13Specification rsa5 = X13Specification.RSA5;
   // Process
   IProcResults rslts = X13ProcessingFactory.process(input, rsa5);
   // Get D8
   TsData si = rslts.getData("d8", TsData.class);
   // Get the decomposition mode
   DecompositionMode mode = rslts.getData("mode", DecompositionMode.class);
   // Create the test
   CombinedSeasonalityTest test = new CombinedSeasonalityTest(si, mode.isMultiplicative());
   // Retrieve the summary of the test
   System.out.println(test.getSummary());
   // Retrieve some details
   SeasonalityTest stableSeasonality = test.getStableSeasonality();
   System.out.println(stableSeasonality.getPValue());

   // The same for Tramo-Seats
   // Using a pre-defined specification
   TramoSeatsSpecification rsafull=TramoSeatsSpecification.RSAfull;
   // Process
   rslts = TramoSeatsProcessingFactory.process(input, rsafull);
   // Get SI
   si = rslts.getData("si_cmp", TsData.class);
   // Get the decomposition mode
   mode = rslts.getData("mode", DecompositionMode.class);
   // Create the test
   test = new CombinedSeasonalityTest(si, mode.isMultiplicative());
   // Retrieve the summary of the test
   System.out.println(test.getSummary());
   // Retrieve some details
   stableSeasonality = test.getStableSeasonality();
   System.out.println(stableSeasonality.getPValue());

```
 