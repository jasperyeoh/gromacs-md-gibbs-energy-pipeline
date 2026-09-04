# Usage Examples

This document provides practical examples of how to use the GROMACS Gibbs Free Energy Analysis Pipeline for different scenarios.

## 🚀 Quick Start Examples

### Example 1: Basic Analysis
Run the complete pipeline for a beta system:

```bash
# Navigate to the pipeline directory
cd gromacs-gibbs-pipeline

# Ensure your data is in the correct location
mkdir -p data/CPPF+beta
cp your_files/* data/CPPF+beta/

# Run the automated analysis
bash scripts/run_gibbs_analysis.sh beta
```

### Example 2: Manual Step-by-Step
For more control over each step:

```bash
# Step 1: Align trajectory
gmx trjconv -f md_0_1_processed.xtc -s md_0_1.tpr -fit rot+trans -o md_fit.xtc

# Step 2: Calculate covariance
gmx covar -s md_0_1.tpr -f md_fit.xtc -o eigenval.xvg -v eigenvec.trr -xpma covar.xpm

# Step 3: Project onto PCs
gmx anaeig -v eigenvec.trr -s md_0_1.tpr -f md_fit.xtc -first 1 -last 1 -proj pc1.xvg
gmx anaeig -v eigenvec.trr -s md_0_1.tpr -f md_fit.xtc -first 2 -last 2 -proj pc2.xvg

# Step 4: Combine PCs
paste pc1.xvg pc2.xvg | awk '{print $1, $2, $4}' > gsham_input.xvg

# Step 5: Generate FES
gmx sham -f gsham_input.xvg -ls FES.xpm

# Step 6: Convert to text
python scripts/xpm2txt.py -f FES.xpm -o free_energy_landscape.txt

# Step 7: Visualize
python scripts/plot_gibbs_landscape.py --input free_energy_landscape.txt
```

## 🎨 Visualization Examples

### Example 3: Custom Visualization Parameters
Generate a high-resolution plot with custom settings:

```bash
python scripts/plot_gibbs_landscape.py \
    --input free_energy_landscape.txt \
    --output high_res_landscape.png \
    --format png \
    --dpi 600 \
    --grid-size 200 \
    --smoothing 1.0 \
    --title "High-Resolution Gibbs Free Energy Landscape"
```

### Example 4: Multiple Output Formats
Generate the same plot in different formats:

```bash
# SVG for publications
python scripts/plot_gibbs_landscape.py \
    --input free_energy_landscape.txt \
    --output landscape.svg \
    --format svg

# PNG for presentations
python scripts/plot_gibbs_landscape.py \
    --input free_energy_landscape.txt \
    --output landscape.png \
    --format png \
    --dpi 300

# PDF for documents
python scripts/plot_gibbs_landscape.py \
    --input free_energy_landscape.txt \
    --output landscape.pdf \
    --format pdf
```

### Example 5: Different Smoothing Levels
Compare different smoothing levels:

```bash
# Minimal smoothing (preserves more detail)
python scripts/plot_gibbs_landscape.py \
    --input free_energy_landscape.txt \
    --output landscape_detailed.png \
    --smoothing 0.5

# Moderate smoothing (default)
python scripts/plot_gibbs_landscape.py \
    --input free_energy_landscape.txt \
    --output landscape_moderate.png \
    --smoothing 1.5

# Heavy smoothing (very smooth)
python scripts/plot_gibbs_landscape.py \
    --input free_energy_landscape.txt \
    --output landscape_smooth.png \
    --smoothing 3.0
```

## 🔬 Advanced Analysis Examples

### Example 6: Batch Processing Multiple Systems
Process multiple systems in a loop:

```bash
#!/bin/bash
systems=("alpha" "beta" "gamma")

for system in "${systems[@]}"; do
    echo "Processing $system system..."
    bash scripts/run_gibbs_analysis.sh "$system"
done
```

### Example 7: Custom Data Directory Structure
If your data is organized differently:

```bash
# Modify the script to point to your data location
# Edit scripts/run_gibbs_analysis.sh and change:
# WORK_DIR="../data/CPPF+$SYSTEM"
# to your actual data path, e.g.:
# WORK_DIR="/path/to/your/data/$SYSTEM"
```

### Example 8: Python Integration
Use the pipeline within a Python script:

```python
import subprocess
import os

def run_gibbs_analysis(system_type, data_dir):
    """Run Gibbs analysis for a given system."""
    
    # Change to data directory
    os.chdir(f"{data_dir}/CPPF+{system_type}")
    
    # Run GROMACS commands
    commands = [
        "gmx trjconv -f md_0_1_processed.xtc -s md_0_1.tpr -fit rot+trans -o md_fit.xtc",
        "gmx covar -s md_0_1.tpr -f md_fit.xtc -o eigenval.xvg -v eigenvec.trr -xpma covar.xpm",
        # ... more commands
    ]
    
    for cmd in commands:
        subprocess.run(cmd, shell=True, input="4\n", text=True)
    
    # Generate visualization
    subprocess.run([
        "python", "../../scripts/plot_gibbs_landscape.py",
        "--input", "free_energy_landscape.txt",
        "--output", f"../../examples/landscape_{system_type}.svg"
    ])

# Usage
run_gibbs_analysis("beta", "/path/to/data")
```

## 🐛 Troubleshooting Examples

### Example 9: Handling Missing Files
Check for required files before running:

```bash
#!/bin/bash
REQUIRED_FILES=("md_0_1_processed.xtc" "md_0_1.tpr" "md_topol.pdb")

for file in "${REQUIRED_FILES[@]}"; do
    if [ ! -f "$file" ]; then
        echo "ERROR: Missing required file: $file"
        exit 1
    fi
done

echo "All required files found. Proceeding with analysis..."
```

### Example 10: Memory Optimization
For large trajectories, subsample before analysis:

```bash
# Subsample trajectory (take every 10th frame)
gmx trjconv -f md_0_1_processed.xtc -s md_0_1.tpr -skip 10 -o md_subsampled.xtc

# Use subsampled trajectory for analysis
gmx covar -s md_0_1.tpr -f md_subsampled.xtc -o eigenval.xvg -v eigenvec.trr -xpma covar.xpm
```

### Example 11: Quality Control
Check the quality of your analysis:

```bash
# Check eigenvalue distribution
grep -v "^@" eigenval.xvg | head -10

# Check PC projections
grep -v "^@" pc1.xvg | head -5
grep -v "^@" pc2.xvg | head -5

# Verify free energy data
head -10 free_energy_landscape.txt
```

## 📊 Data Analysis Examples

### Example 12: Extract Energy Statistics
Analyze the free energy distribution:

```python
import numpy as np
import matplotlib.pyplot as plt

# Load free energy data
data = np.loadtxt("free_energy_landscape.txt")
energies = data[:, 2]

# Calculate statistics
min_energy = np.min(energies)
max_energy = np.max(energies)
mean_energy = np.mean(energies)
std_energy = np.std(energies)

print(f"Energy range: {min_energy:.2f} to {max_energy:.2f} kJ/mol")
print(f"Mean ± std: {mean_energy:.2f} ± {std_energy:.2f} kJ/mol")

# Plot energy distribution
plt.hist(energies, bins=50, alpha=0.7)
plt.xlabel("Free Energy (kJ/mol)")
plt.ylabel("Frequency")
plt.title("Free Energy Distribution")
plt.show()
```

### Example 13: Compare Multiple Systems
Compare free energy landscapes from different systems:

```python
import numpy as np
import matplotlib.pyplot as plt

systems = ["alpha", "beta"]
colors = ["red", "blue"]

fig, ax = plt.subplots(figsize=(10, 6))

for i, system in enumerate(systems):
    data = np.loadtxt(f"free_energy_landscape_{system}.txt")
    energies = data[:, 2]
    
    ax.hist(energies, bins=30, alpha=0.6, label=f"{system} system", color=colors[i])

ax.set_xlabel("Free Energy (kJ/mol)")
ax.set_ylabel("Frequency")
ax.set_title("Free Energy Distribution Comparison")
ax.legend()
plt.show()
```

## 🔧 Customization Examples

### Example 14: Custom Color Schemes
Modify the plotting script for different color schemes:

```python
# In plot_gibbs_landscape.py, change the colormap:
# From: cmap = plt.colormaps["RdYlBu_r"]
# To:   cmap = plt.colormaps["viridis"]  # or "plasma", "inferno", etc.
```

### Example 15: Custom Plot Layout
Create a different plot layout:

```python
# Modify the subplot arrangement in plot_gibbs_landscape.py:
# From: fig = plt.figure(figsize=(14, 6))
#       ax1 = fig.add_subplot(1, 2, 1, projection='3d')
#       ax2 = fig.add_subplot(1, 2, 2)
# To:   fig = plt.figure(figsize=(12, 8))
#       ax1 = fig.add_subplot(2, 1, 1, projection='3d')
#       ax2 = fig.add_subplot(2, 1, 2)
```

These examples should help you get started with the pipeline and customize it for your specific needs. Feel free to adapt them to your particular use case!
