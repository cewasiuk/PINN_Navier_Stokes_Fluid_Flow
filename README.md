# PINN_Navier_Stokes: Multi-Resolution Navier-Stokes

A physics-informed neural network predicting steady incompressible 2D channel flow
at arbitrary length scales, trained purely from the governing equations with no solver data.
Features exact continuity, hard no-slip enforcement, and a post-training mass conservation
audit that revealed and corrected a fourfold gap flux violation hidden inside the wall mask.
