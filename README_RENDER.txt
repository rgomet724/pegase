services:
  - type: web
    name: pegase
    env: node
    plan: free
    buildCommand: npm install
    startCommand: npm start
    envVars:
      - key: NODE_VERSION
        value: 20
      - key: DATA_DIR
        value: /var/data
    disk:
      name: pegase-data
      mountPath: /var/data
      sizeGB: 1
