# Code Book

## Source Data
The data used in this project comes from the **Human Activity Recognition Using Smartphones Dataset** collected from the accelerometers and gyroscopes of Samsung Galaxy S smartphones worn by 30 volunteers (aged 19–48) performing six activities.

* **Source URL:** https://cloudfront.net

## Transformations Performed (`run_analysis.R`)
1. **Merging (`Merged_Data`)**: Combined `x_train` and `x_test` (`X`), `y_train` and `y_test` (`Y`), and `subject_train` and `subject_test` (`Subject`) via `rbind()`, then merged all three via `cbind()` (10,299 rows, 563 variables).
2. **Extracting Mean & Standard Deviation (`TidyData`)**: Selected `subject`, `code` (activity), and all columns containing `mean` or `std` (88 variables total).
3. **Descriptive Activity Names**: Replaced numeric activity IDs (`1`–`6`) with labels from `activity_labels.txt`.
4. **Descriptive Variable Names**: Cleaned column headers by removing punctuation and expanding abbreviations:
   * `^t` → `Time`
   * `^f` → `Frequency`
   * `Acc` → `Accelerometer`
   * `Gyro` → `Gyroscope`
   * `BodyBody` → `Body`
   * `Mag` → `Magnitude`
   * `.mean...` → `Mean`
   * `.std...` → `STD`
5. **Final Summarized Tidy Dataset (`FinalData` / `tidy_data.txt`)**: Grouped `TidyData` by `subject` and `activity` and calculated the mean of every measurement variable across all observations for each pair, producing **180 rows** (30 subjects × 6 activities) and **88 columns**.

## Variables in `tidy_data.txt`
### Identifiers
* **`subject`**: Integer ID (`1` to `30`) identifying the volunteer participant.
* **`activity`**: Factor/character string describing the activity performed (`WALKING`, `WALKING_UPSTAIRS`, `WALKING_DOWNSTAIRS`, `SITTING`, `STANDING`, `LAYING`).

### Measurement Averages (86 Variables)
All remaining 86 columns represent the **mean** of normalized sensor signals (bounded within `[-1, 1]`, unitless) grouped by `subject` and `activity`, across axes `X`, `Y`, and `Z`:
* **Time-domain Body & Gravity Acceleration**: `TimeBodyAccelerometerMeanX/Y/Z`, `TimeBodyAccelerometerSTDX/Y/Z`, `TimeGravityAccelerometerMeanX/Y/Z`, `TimeGravityAccelerometerSTDX/Y/Z`
* **Time-domain Jerk & Gyroscope Signals**: `TimeBodyAccelerometerJerkMeanX/Y/Z`, `TimeBodyAccelerometerJerkSTDX/Y/Z`, `TimeBodyGyroscopeMeanX/Y/Z`, `TimeBodyGyroscopeSTDX/Y/Z`, `TimeBodyGyroscopeJerkMeanX/Y/Z`, `TimeBodyGyroscopeJerkSTDX/Y/Z`
* **Time-domain Magnitude Signals**: `TimeBodyAccelerometerMagnitudeMean`, `TimeBodyAccelerometerMagnitudeSTD`, `TimeGravityAccelerometerMagnitudeMean`, `TimeGravityAccelerometerMagnitudeSTD`, `TimeBodyAccelerometerJerkMagnitudeMean`, `TimeBodyAccelerometerJerkMagnitudeSTD`, `TimeBodyGyroscopeMagnitudeMean`, `TimeBodyGyroscopeMagnitudeSTD`, `TimeBodyGyroscopeJerkMagnitudeMean`, `TimeBodyGyroscopeJerkMagnitudeSTD`
* **Frequency-domain (FFT) Signals**: `FrequencyBodyAccelerometerMeanX/Y/Z`, `FrequencyBodyAccelerometerSTDX/Y/Z`, `FrequencyBodyAccelerometerMeanFreqX/Y/Z`, `FrequencyBodyAccelerometerJerkMeanX/Y/Z`, `FrequencyBodyAccelerometerJerkSTDX/Y/Z`, `FrequencyBodyAccelerometerJerkMeanFreqX/Y/Z`, `FrequencyBodyGyroscopeMeanX/Y/Z`, `FrequencyBodyGyroscopeSTDX/Y/Z`, `FrequencyBodyGyroscopeMeanFreqX/Y/Z`, plus corresponding `Magnitude` variables
* **Angle Variables**: `AngleTimeBodyAccelerometerMeanGravity`, `AngleTimeBodyAccelerometerJerkMeanGravityMean`, `AngleTimeBodyGyroscopeMeanGravityMean`, `AngleTimeBodyGyroscopeJerkMeanGravityMean`, `AngleXGravityMean`, `AngleYGravityMean`, `AngleZGravityMean`
