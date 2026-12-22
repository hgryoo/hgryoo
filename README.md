<h1 align="center">Hi there, I'm Hyung-Gyu Ryoo 👋</h1>

<p align="center">
  <em>Database kernel engineer at CUBRID, building new capabilities into a mature relational engine and keeping it fast and correct under concurrency.</em>
</p>

<p align="center">
  <a href="https://hgryoo.dev"><img alt="Blog" src="https://img.shields.io/badge/blog-hgryoo.dev-1f6feb?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/hgryoo9264/"><img alt="LinkedIn" src="https://img.shields.io/badge/linkedin-hgryoo9264-0a66c2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://github.com/CUBRID/cubrid"><img alt="CUBRID" src="https://img.shields.io/badge/working%20on-CUBRID-2ea44f?style=flat-square&logo=databricks&logoColor=white"></a>
  <a href="https://twitter.com/hg_ryoo"><img alt="Twitter" src="https://img.shields.io/badge/twitter-@hg__ryoo-1da1f2?style=flat-square&logo=twitter&logoColor=white"></a>
  <a href="mailto:hgryoo@cubrid.com"><img alt="Email" src="https://img.shields.io/badge/email-hgryoo%40cubrid.com-d14836?style=flat-square&logo=gmail&logoColor=white"></a>
  <img alt="Location" src="https://img.shields.io/badge/Seoul-South%20Korea-blue?style=flat-square&logo=googlemaps&logoColor=white">
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=hgryoo&color=2ea44f&style=flat-square&label=profile+views">
</p>

<p align="center">
  <img alt="C++" src="https://img.shields.io/badge/-C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white">
  <img alt="C" src="https://img.shields.io/badge/-C-A8B9CC?style=flat-square&logo=c&logoColor=black">
  <img alt="Java" src="https://img.shields.io/badge/-Java-007396?style=flat-square&logo=openjdk&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="SQL" src="https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img alt="CMake" src="https://img.shields.io/badge/-CMake-064F8C?style=flat-square&logo=cmake&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white">
</p>

---

### 🧑‍💻 About me

I'm a database kernel engineer working on **[CUBRID](https://github.com/CUBRID/cubrid)**, an open-source relational DBMS. Over eight years, I've worked my way from query processing down to transactions and storage.

I led **PL/CSQL**, CUBRID's own procedural language, from specification to release in 11.4. That meant adding a compiler to a mature engine and redesigning how stored routines run, across the database server and a separate PL server.

These days I work on how the engine holds up when many transactions run at once. I find where it slows down or breaks its guarantees, and fix it, starting from a measurement or a reproduction.

Before CUBRID, I researched **spatio-temporal databases and 3D GIS**: indoor space modelling on the OGC IndoorGML standard, and 3D geometry in GeoServer and GeoTools, which I presented at FOSS4G 2017. I'm still interested in how a database engine should store and index spatial data.

---

### 🎓 Background

- 🏢 **CUBRID** — Database kernel engineer · contributor since 2018
- 🎓 **Pusan National University** — Integrated M.S./Ph.D. program in Spatio-Temporal Databases & GIS (2015–2018, *coursework completed, degree not conferred*)
- ✍️ Notes & write-ups on [hgryoo.dev](https://hgryoo.dev)

---

### 🧭 What I dig into

- **Database internals** — query processing, transactions and MVCC, locking, storage and indexing
- **Spatial data in databases** — 3D geometry, spatial indexing, OGC standards such as IndoorGML
- **Systems performance** — lock contention, profiling, reproducible benchmarks
- **Open-source engineering** — code review, test infrastructure, development process

---

### 📌 Selected open-source projects

- **[CUBRID](https://github.com/CUBRID/cubrid)** — Open-source RDBMS built from the ground up in C/C++ — its own storage, transaction, and query layers, with built-in HA for production OLTP workloads.
- **[cubrid-testkit](https://github.com/cubrid-systems/cubrid-testkit)** — A drop-in runner for CUBRID's functional tests that takes over the legacy runner's tasks one at a time.
- **[cubrid-cluster-sandbox](https://github.com/cubrid-systems/cubrid-cluster-sandbox)** — Stands up a multi-node CUBRID cluster in containers and reproduces replication lag, split brain, and failback on demand.
- **[cubrid-importdb](https://github.com/cubrid-systems/cubrid-importdb)** — An out-of-tree bulk reloader that makes the engine check foreign keys. Unofficial, not validated in production.

---

### 🌳 Contribution garden

<p align="center">
  <a href="https://github.com/yoshi389111/github-profile-3d-contrib">
    <img src="./profile-3d-contrib/profile-night-green.svg" alt="hgryoo's 3D contribution chart">
  </a>
</p>

---

<p align="center">
  <em>"Databases are just a very opinionated way of agreeing on the truth."</em>
</p>
