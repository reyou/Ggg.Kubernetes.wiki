* Title:	Dashboards — Graylog 2.3.2 documentation
  * Url:	http://docs.graylog.org/en/2.3/pages/dashboards.html

* Title:	Monitor your Kubernetes Cluster – Kevin Monroe – Medium
  * Url:	https://medium.com/@kwmonroe/monitor-your-kubernetes-cluster-a856d2603ec3

The Graylog stack includes the following:

1. **apache2**: reverse proxy for the graylog web interface
1. **elasticsearch**: document database for the logs
1. **filebeat**: forwards logs from K8s master/workers to graylog
1. **graylog**: provides an api for log collection and an interface for analysis
1. **mongodb**: database for graylog metadata