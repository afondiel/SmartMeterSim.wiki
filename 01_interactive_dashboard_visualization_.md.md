# Chapter 1: Interactive Dashboard Visualization

Imagine your home or a big building has a "brain" that tracks how much electricity it's using. But what's the use of that brain if you can't *see* what it's thinking? That's where the **Interactive Dashboard Visualization** comes in!

Think of it like the dashboard in your car. It shows you how fast you're going, how much fuel you have, and other important information at a glance. Our SmartMeterSim project needs something similar – a "control panel" or "display screen" that shows you how much energy your simulated house is consuming, right now!

### Why Do We Need a Dashboard?

The SmartMeterSim project collects lots of energy data. This data is like a stream of numbers: "At 10:00 AM, 2.5 kW; at 10:01 AM, 2.3 kW," and so on. Just looking at a long list of numbers isn't very helpful for spotting trends or understanding your energy usage.

The dashboard solves this problem by taking all those numbers and turning them into easy-to-understand **tables** and **charts**. It's like having a smart TV dedicated to showing your energy footprint!

**Our Goal:** By the end of this chapter, you'll understand how to launch and interact with the SmartMeterSim dashboard to see your energy data.

### What is the Interactive Dashboard?

The Interactive Dashboard for SmartMeterSim is built using a tool called **Gradio**. Gradio helps us create a simple web-based interface that anyone can use in their browser, without needing to be a coding expert.

Here's what our dashboard does:

*   **Reads Data:** It loads energy data that has been saved in a special file (like a logbook).
*   **Shows Data:** It presents this data in simple tables and visual charts.
*   **Allows Interaction:** You can choose what kind of chart you want to see (like a bar chart or a line graph) and what specific information you want to display (like just the energy use, or the energy use with the time).

This interactivity helps you quickly understand your energy habits. For example, you might see that you use a lot more energy on certain days or at certain times, which can help you make smart choices to save power!

### How to Use the Dashboard

To start the dashboard, you'll use a Python script named `gradio_app.py` located in the `dashboard/` folder. This script needs to know where your energy data is saved.

The energy data is typically saved in a file like `data/mqtt_received_data_demo.json`. This file stores the energy readings like this:

```json
[
    {"timestamp": "01/01/2025", "energy_kW": "2.386"},
    {"timestamp": "02/01/2025", "energy_kW": "2.305"},
    {"timestamp": "03/01/2025", "energy_kW": "2.401"},
    // ... many more entries ...
    {"timestamp": "31/01/2025", "energy_kW": "4.233"}
]
```
Each entry tells us the `timestamp` (when the reading was taken) and `energy_kW` (how much power was being used in kilowatts).

**Step 1: Open your Terminal or Command Prompt.**

**Step 2: Navigate to the `SmartMeterSim` project folder.**
If you've followed the setup steps in the `README.md`, you should be in the `SmartMeterSim` folder.

**Step 3: Run the dashboard script.**
You need to tell the script where the data file is. Use the `--logFile` option:

```bash
python3 dashboard/gradio_app.py --logFile data/mqtt_received_data_demo.json
```

**What happens next?**

After running this command, your terminal will show some messages from Gradio, and then it will usually open a new tab in your web browser. This new tab is your interactive energy dashboard!

You will see:
*   A title: "⚡ SmartMeterSim Dashboard ⚡"
*   On the left, controls like checkboxes for "Power" and "Timestamp", and a dropdown menu to "Select Visualization" (Table, Line Plot, Histogram).
*   On the right, a large area where the data will be displayed, initially as a table.

Try these interactions:
1.  **Change "Select Visualization"**: Click the dropdown and choose "Line Plot" or "Histogram" to see how the data looks in different chart types.
2.  **Toggle Checkboxes**: Uncheck "Power" or "Timestamp" to see how the displayed data changes. For instance, if you uncheck "Timestamp" while viewing a Line Plot, the plot won't be able to show a trend over time.
3.  **Click "Refresh Data"**: If the underlying data file changes (which happens when the [Real-time Data Collection & Persistence](02_real_time_data_collection___persistence_.md) is running), clicking this button will load the latest information.

### How it Works Under the Hood

Let's take a quick peek at how `gradio_app.py` creates this dashboard.

#### 1. Loading the Energy Data

The first important job of the dashboard is to read the energy data from the `mqtt_received_data_demo.json` file. This is handled by the `load_data()` function:

```python
import pandas as pd # Used to work with data tables easily
import json         # Used to read JSON files
import os           # Used to check if file exists

LOG_FILE = "data/mqtt_received_data_demo.json" # Our example data file

def load_data():
    if not os.path.exists(LOG_FILE): # Check if the data file exists
        return pd.DataFrame(columns=["timestamp", "energy_kW"]) # Return empty table if not
    
    with open(LOG_FILE, "r") as file:
        data = json.load(file) # Read the saved energy data from the file
        df = pd.DataFrame(data) # Turn the data into a structured table (like in Excel)
        
        # Make sure 'energy_kW' is a number and 'timestamp' is a proper date
        df['energy_kW'] = df['energy_kW'].astype(float)
        df['timestamp'] = pd.to_datetime(df['timestamp'], format='%d/%m/%Y')
        
        return df.head(10) # We only show the first 10 readings for a quick view
```
This `load_data` function is crucial because it's the bridge between the saved energy readings (which come from the [Real-time Data Collection & Persistence](02_real_time_data_collection___persistence_.md) process) and what you see on the screen. It reads the raw JSON data and converts it into a `DataFrame`, which is a powerful table format that makes it easy to work with data in Python, especially for creating plots.

#### 2. Building the Dashboard Layout

Gradio lets us define the layout of our dashboard using Python code. We arrange elements like checkboxes, dropdowns, buttons, and the display areas for tables and plots.

```python
import gradio as gr
# ... (other imports like pandas, json, os)

with gr.Blocks(css=custom_css) as app: # Starts building our dashboard "app"
    gr.Markdown("<h1 style='text-align: center;'>⚡ SmartMeterSim Dashboard ⚡</h1>") 
    gr.Markdown("<h3 style='text-align: center;'>📈 Optimize your energy footprint instantly with real-time usage data.</h3>")
    
    with gr.Row(): # This creates a row to put items side-by-side
        with gr.Column(scale=2): # This is the left column for controls
            gr.Markdown("## 💡 Measurements")
            measure_power = gr.Checkbox(label="Power", value=True) # A checkbox for power
            measure_timestamp = gr.Checkbox(label="Timestamp", value=True) # A checkbox for time
            
            gr.Markdown("## 📊 Graphs")
            plot_type = gr.Dropdown(["Table", "Line Plot", "Histogram"], value="Table", label="Select Visualization") # Dropdown for chart type
            
            refresh_btn = gr.Button("🔄 Refresh Data") # A button to refresh
        
        with gr.Column(scale=8): # This is the right column for displaying data
            df_display = gr.Dataframe(value=load_data(), label="Energy Data Table", interactive=False) # Where the table shows up
            line_plot = gr.LinePlot(visible=False) # Area for the line plot (initially hidden)
            bar_plot = gr.BarPlot(visible=False) # Area for the bar plot (initially hidden)

    # ... (code to connect interactions)
```
In this snippet, `gr.Blocks` is like an empty canvas. `gr.Markdown` adds text, `gr.Row` divides the screen horizontally, and `gr.Column` divides it vertically. `gr.Checkbox`, `gr.Dropdown`, and `gr.Button` are the interactive controls you see. `gr.Dataframe`, `gr.LinePlot`, and `gr.BarPlot` are the areas where your energy data is visualized. Notice that the plots are initially `visible=False` because the table is shown first.

#### 3. Connecting the Interactions

The dashboard needs to react when you click a button or change a selection. This is handled by connecting the UI elements to Python functions.

```python
# ... (UI elements setup)

refresh_btn.click( # When the refresh button is clicked...
    fn=generate_dashboard, # ...run this function
    inputs=[plot_type, measure_power, measure_timestamp], # ...using values from these controls
    outputs=[df_display, line_plot, bar_plot] # ...and update these display areas
)

plot_type.change( # When the plot type dropdown is changed...
    fn=generate_dashboard, # ...run the same function
    inputs=[plot_type, measure_power, measure_timestamp], # ...using values from these controls
    outputs=[df_display, line_plot, bar_plot] # ...and update these display areas
)

def generate_dashboard(plot_type, show_power, show_timestamp):
    df = load_data() # Always load the latest data
    
    # Decide which columns (Timestamp, Power) to display based on checkboxes
    columns_to_show = []
    if show_timestamp:
        columns_to_show.append("timestamp")
    if show_power:
        columns_to_show.append("energy_kW")
    
    df_filtered = df[columns_to_show] # Keep only the selected columns

    # Update the table display: show it if 'Table' is selected, hide otherwise
    table_update = gr.update(value=df_filtered, visible=(plot_type == "Table"))
    
    # Update the line plot display: show it if 'Line Plot' is selected, hide otherwise
    line_plot_update = gr.update(
        value=df_filtered,
        x="timestamp" if show_timestamp else None,
        y="energy_kW" if show_power else None,
        visible=(plot_type == "Line Plot")
    )
    
    # Update the bar plot display: show it if 'Histogram' is selected, hide otherwise
    bar_plot_update = gr.update(
        value=df_filtered,
        x="timestamp" if show_timestamp else "energy_kW",
        y="energy_kW" if show_power else None,
        visible=(plot_type == "Histogram")
    )

    return table_update, line_plot_update, bar_plot_update # Return updates for Gradio to apply
```
The `generate_dashboard` function is the core logic that decides what to show. When you click "Refresh" or change the plot type, this function re-runs. It first `load_data()` to get the freshest information. Then, based on your selections (like `plot_type` and `show_power`), it uses `gr.update` to tell Gradio which display areas should be visible and what data they should show. This makes the dashboard feel alive and responsive!

#### Sequence of Events

Here's a simple flow of how the dashboard works:

```mermaid
sequenceDiagram
    participant User
    participant DashboardApp
    participant LogFile

    User->>DashboardApp: Starts the app (e.g., via `python3` command)
    DashboardApp->>LogFile: Reads energy data (via `load_data()`)
    LogFile-->>DashboardApp: Provides saved energy data
    DashboardApp->>User: Displays initial dashboard (e.g., table view)

    User->>DashboardApp: Selects "Line Plot" or clicks "Refresh Data"
    DashboardApp->>LogFile: Reads updated energy data (if any changes)
    LogFile-->>DashboardApp: Provides latest energy data
    DashboardApp->>DashboardApp: Re-generates display based on user choices (`generate_dashboard()`)
    DashboardApp->>User: Updates dashboard view (e.g., shows line plot)
```

This simple sequence shows how the User interacts with the DashboardApp, which then gets its data from the LogFile and updates the display.

### Conclusion

In this chapter, you've learned about the **Interactive Dashboard Visualization** in SmartMeterSim. You now know that it's your "control panel" to see your energy data, how to run it using `gradio_app.py`, and how to interact with its different display options. You also got a brief glimpse into how it loads data and updates the display based on your choices.

The dashboard is great for seeing data, but where does that data come from in the first place? That's what we'll explore in the next chapter, where we'll dive into how SmartMeterSim collects and saves this energy information.

[Next Chapter: Real-time Data Collection & Persistence](02_real_time_data_collection___persistence_.md)