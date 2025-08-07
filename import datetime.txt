import datetime

# ---------- Inputs ----------
project_id = input("Enter Project ID: ").strip()
vm_input = input("Enter VM IPs (comma-separated): ").strip()
vm_ips = [ip.strip() for ip in vm_input.split(",")]

# ---------- Format VM List ----------
formatted_vms = ""
for i, ip in enumerate(vm_ips, start=1):
    formatted_vms += f"\\n{i}. {ip}"

# ---------- Generate JSON Payload ----------
payload = f"""--data-raw '{{
  "backout_plan": "If any developer/team/customer requests exemption for any of these VMs, dequarantine them.\\nIf exemption is requested for a project service, then enable those specific services and document the exemptions.",
  "priority": "4",
  "modified_by": "api_bo9space",
  "implementation_plan": "1. List all VMs in {project_id} using gcloud CLI \\n2. Recursively add \\"quarantine-net\\" tag to each VM. \\nThe VMs are quarantined now.\\n\\n3. List all active services in {project_id}.\\n4. Disable each service one by one. \\nAll services in the project are disabled now.",
  "justification": "Cost optimization – DevCos Uplift programme",
  "requested_by": "adganesan",
  "risk": "Low",
  "start_date": "{datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")}",
  "test_duration": "30",
  "test_plan": "Verify that each VM is quarantined and project services are disabled.",
  "type": "Standard",
  "u_atb_cust_impact": "0",
  "u_service_category": "Cloud GCP Request",
  "u_category_type": "GCP Management",
  "u_category_subtype": "Direct Updates",
  "deployment_category": "Config",
  "environment": "Development",
  "u_deployment_vehicle": "CCOE-Rainbow",
  "u_impacted_sit": "PayPal",
  "u_site_components": "None",
  "u_task_impact": "This action should not cause any site impact.",
  "assigned_to": "adganesan",
  "assignment_group": "Public Cloud Engineering",
  "description": "Disable all project services in {project_id} and quarantine the following VMs:{formatted_vms}",
  "short_description": "Quarantine all VMs in project {project_id} and disable project services",
  "u_availability_zone": "us-central1"
}}'"""

# ---------- Output ----------
print("\nGenerated Payload:\n")
print(payload)