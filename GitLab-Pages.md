1. Firstly, enable `Pipelines` in your project (Project settings > General > Project Visibility > Repository > Pipelines).

2. Then follow Florian's instructions:
```
Hi Kenan,

first of all you need to know how GitLab CI works (https://docs.gitlab.com/ce/ci/README.html)

For GitLab Pages you have to do following actions:

- your own GitLab Runner on any server u want (https://docs.gitlab.com/runner/install/)
- Bind the Runner with our GitLab instance (https://docs.gitlab.com/runner/register/)
- Write a CI config file (.gitlab-ci.yml) (https://docs.gitlab.com/ce/user/project/pages/introduction.html)

Video:

How to Publish a Website with GitLab Pages (https://www.youtube.com/watch?v=TWqh9MtT4Bg)

Example project:

https://git.gesis.org/florian.frings/hugo-pages
http://florian.frings.git.gesis.org/hugo-pages/
```

or follow GitLab Pages documentation: https://git.gesis.org/help/user/project/pages/index.md

3. Links for installation:

- https://docs.gitlab.com/runner/install/linux-repository.html
- https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-using-the-repository

4. iLCM documentation example:

- https://git.gesis.org/ilcm/documentation/settings/ci_cd or https://git.gesis.org/ilcm/ilcm.git.gesis.org/settings/ci_cd -> where to find URL during the Runner setup and registration token
- https://git.gesis.org/ilcm/documentation/pages or https://git.gesis.org/ilcm/ilcm.git.gesis.org/pages
- http://ilcm.git.gesis.org/ -> link to documentation if you rename repo path in project general settings to `ilcm.git.gesis.org`
- http://ilcm.git.gesis.org/documentation/ -> if repo path stays as `documentation`