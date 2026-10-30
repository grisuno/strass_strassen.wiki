# Recipe: Reduce File Complexity

Target hotspot: [`xray_tensor_diffractometer.py`](https://github.com/grisuno/strass_strassen/blob/f08f59266567f34a64858f844da1472fd249ff3e/xray_tensor_diffractometer.py)
(complexity 1.0, centrality 1.0)

1. Read dependents: `grep -n 'xray_tensor_diffractometer.py' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
