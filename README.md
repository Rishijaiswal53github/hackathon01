# hackathon01
In this repository , solution of last mile delivery route is solved in python


import pandas as pd
from scipy import stats

# 1. Load the dataset
df = pd.read_csv('last_mile_delivery_dataset.csv')

# 2. Data Cleaning: Extract hour from order_time
df['hour'] = pd.to_datetime(df['order_time'], format='%H:%M').dt.hour

def analyze_peak_hours(df, peak_hours, interpretation_name):
    # Categorize orders into Peak and Off-Peak
    df['is_peak'] = df['hour'].isin(peak_hours)
    
    peak_df = df[df['is_peak']]
    off_peak_df = df[~df['is_peak']]
    
    # Calculate means
    mean_peak = peak_df['delay_mins'].mean()
    mean_off_peak = off_peak_df['delay_mins'].mean()
    difference = mean_peak - mean_off_peak
    
    # Perform Independent t-test for statistical significance
    t_stat, p_val = stats.ttest_ind(peak_df['delay_mins'], off_peak_df['delay_mins'], equal_var=False)
    
    # Print the findings
    print(f"=== {interpretation_name} ===")
    print(f"Peak Hours Hours included: {peak_hours}")
    print(f"Average Delay during Peak Hours: {mean_peak:.2f} minutes (Total Orders: {len(peak_df)})")
    print(f"Average Delay during Off-Peak Hours: {mean_off_peak:.2f} minutes (Total Orders: {len(off_peak_df)})")
    print(f"Quantified Difference (Peak - Off-Peak): {difference:.2f} minutes")
    print(f"Statistical Significance (p-value): {p_val:.4e}")
    if p_val < 0.05:
        print("Conclusion: Yes, orders placed during peak hours have a significantly HIGHER delay.\n")
    else:
        print("Conclusion: No significant difference found.\n")

# Interpretation 1: Strict (8-10 AM means hours 8,9; 5-8 PM means hours 17,18,19)
strict_peak = [8, 9, 17, 18, 19]
analyze_peak_hours(df, strict_peak, "Interpretation 1: Strict Interval Bounds")

# Interpretation 2: Inclusive (8-10 AM includes hour 10; 5-8 PM includes hour 20)
inclusive_peak = [8, 9, 10, 17, 18, 19, 20]
analyze_peak_hours(df, inclusive_peak, "Interpretation 2: Inclusive Interval Bounds")


import pandas as pd

# Load dataset
df = pd.read_csv('last_mile_delivery_dataset.csv')
df['weather_clean'] = df['weather_condition'].str.strip().str.capitalize()

# 1. Median delay across conditions
weather_median = df[df['weather_clean'].isin(['Clear', 'Rain', 'Fog'])].groupby('weather_clean')['delay_mins'].median()
print("Median Delay by Weather Condition:\n", weather_median)

# 2. Hardest hit order type by rain
rain_df = df[df['weather_clean'] == 'Rain']
rain_stats = rain_df.groupby('order_type')['delay_mins'].agg(['count', 'mean', 'median']).sort_values(by='median', ascending=False)
print("\nRain Impact Across Order Types:\n", rain_stats)


import pandas as pd

# Load dataset
df = pd.read_csv('last_mile_delivery_dataset.csv')
df['weather_clean'] = df['weather_condition'].str.strip().str.capitalize()

# 1. Median delay across conditions
weather_median = df[df['weather_clean'].isin(['Clear', 'Rain', 'Fog'])].groupby('weather_clean')['delay_mins'].median()
print("Median Delay by Weather Condition:\n", weather_median)

# 2. Hardest hit order type by rain
rain_df = df[df['weather_clean'] == 'Rain']
rain_stats = rain_df.groupby('order_type')['delay_mins'].agg(['count', 'mean', 'median']).sort_values(by='median', ascending=False)
print("\nRain Impact Across Order Types:\n", rain_stats)

import pandas as pd
from scipy import stats

df = pd.read_csv('last_mile_delivery_dataset.csv')

# Filter groups
under_2 = df[df['rider_experience_yrs'] < 2]['delay_mins']
over_4 = df[df['rider_experience_yrs'] > 4]['delay_mins']

# Perform T-Test
t_stat, p_val = stats.ttest_ind(under_2, over_4, equal_var=False)

print(f"Rider < 2 Yrs Experience - Mean Delay: {under_2.mean():.2f} mins")
print(f"Rider > 4 Yrs Experience - Mean Delay: {over_4.mean():.2f} mins")
print(f"T-statistic: {t_stat:.4f}, p-value: {p_val:.4e}")
if p_val < 0.05:
    print("Conclusion: Statistically meaningful difference exists.")
else:
    print("Conclusion: NO statistically meaningful difference exists.")

    import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv('last_mile_delivery_dataset.csv')

# Preprocessing & Data Cleaning
df['weather_clean'] = df['weather_condition'].str.strip().str.capitalize()
df['delivery_status_clean'] = df['delivery_status'].str.strip().str.capitalize()
df['is_on_time'] = df['delivery_status_clean'] == 'On-time'
df['vehicle_clean'] = df['vehicle_type'].str.strip().str.capitalize()
df['order_date'] = pd.to_datetime(df['order_date'])
df['month_str'] = df['order_date'].dt.strftime('%Y-%m')

# Standardize city names
def clean_city(c):
    if not isinstance(c, str): return c
    c = c.strip().lower()
    if 'hyd' in c: return 'Hyderabad'
    if 'mum' in c: return 'Mumbai'
    if 'jai' in c: return 'Jaipur'
    if 'pun' in c: return 'Pune'
    if 'chen' in c: return 'Chennai'
    if 'del' in c: return 'Delhi'
    if 'kol' in c: return 'Kolkata'
    if 'ahm' in c: return 'Ahmedabad'
    if 'luc' in c: return 'Lucknow'
    if 'bang' in c or 'beng' in c: return 'Bangalore'
    return c.capitalize()
df['city_clean'] = df['city'].apply(clean_city)

# Plotting the 3-Panel Dashboard
sns.set_theme(style="whitegrid")
fig, axes = plt.subplots(1, 3, figsize=(18, 5))

# Panel 1: City-wise On-Time Rate
city_ot = df.groupby('city_clean')['is_on_time'].mean().sort_values(ascending=False).reset_index()
sns.barplot(x='is_on_time', y='city_clean', data=city_ot, ax=axes[0], palette='viridis')
axes[0].set_title('City-wise On-Time Delivery Rate')
axes[0].set_xlabel('On-Time Rate (Fraction)')
axes[0].set_ylabel('City')
for i, v in enumerate(city_ot['is_on_time']):
    axes[0].text(v + 0.01, i, f"{v*100:.1f}%", va='center', fontsize=10)

# Panel 2: Monthly Delay Trend
monthly_delay = df.groupby('month_str')['delay_mins'].mean().reset_index().sort_values('month_str')
sns.lineplot(x='month_str', y='delay_mins', data=monthly_delay, marker='o', color='b', ax=axes[1], linewidth=2.5)
axes[1].set_title('Monthly Average Delay Trend (2024)')
axes[1].set_xlabel('Month')
axes[1].set_ylabel('Mean Delay (minutes)')
axes[1].set_xticklabels(monthly_delay['month_str'], rotation=45, ha='right')

# Panel 3: Vehicle Type Comparison
vehicle_delay = df.groupby('vehicle_clean')['delay_mins'].mean().sort_values(ascending=False).reset_index()
sns.barplot(x='vehicle_clean', y='delay_mins', data=vehicle_delay, ax=axes[2], palette='magma')
axes[2].set_title('Average Delay by Vehicle Type')
axes[2].set_xlabel('Vehicle Type')
axes[2].set_ylabel('Mean Delay (minutes)')
for i, v in enumerate(vehicle_delay['delay_mins']):
    axes[2].text(i, v + 0.3, f"{v:.1f}m", ha='center', fontsize=10)

plt.tight_layout()
plt.savefig('city_level_performance_dashboard.png', dpi=300)
print("Dashboard image 'city_level_performance_dashboard.png' saved successfully!")
