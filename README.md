# nav2py_template_Pas_CrowdNav

This branch provide the implementation of the Pas_CrowdNav algorithm in the Nav2py template.  
[Original Repository](https://github.com/yejimun/PaS_CrowdNav)

## 📌 Installation

Use Python 3.10 for ROS 2 Humble. The controller uses the PyTorch 2.10.0
and torchvision 0.25.0 pair. From a shell with Python 3.10 available, run

```bash
git clone --branch humble https://github.com/huajian-zeng/Nav2_PaS_CrowdNav.git
cd Nav2_PaS_CrowdNav
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

For the standalone simulator and training scripts, also install the
[PaS dependencies](nav2py_pas_crowdnav_controller/PaS_CrowdNav/README.md),
including Python-RVO2. The Nav2 plugin requires a ROS 2 workspace with
`nav2py` and the ROS dependencies in `package.xml`.
