# PROVOLONE Viewer

The PROVOLONE Viewer is a [ResearchSpace](https://researchspace.org/) app that displays [PROVOLONE provenance metadata](https://www.sari.uzh.ch/en/ardeah.html). You can run it as a standalone Docker installation or add it to an existing ResearchSpace instance.

## Run with Docker

With Docker and Docker Compose installed, run this command from a checkout of this repository.

```sh
docker compose up -d
```

This starts ResearchSpace and Blazegraph. Once ResearchSpace has started, open [localhost:9090](http://localhost:9090). For the default login, see the [ResearchSpace sign-in instructions](https://github.com/researchspace/researchspace-docker-desktop#start-researchspace).

ResearchSpace uses port `9090` and Blazegraph uses port `9091`. If either port is in use, copy `.env.example` to `.env`, change `PORT_RESEARCHSPACE` or `PORT_BLAZEGRAPH`, then run `docker compose up -d`.

Use `docker compose down` to stop the services. Your data is stored in Docker volumes and is available the next time you start them.

## Add to an existing ResearchSpace instance

1. Add this checkout’s `app/` directory to your ResearchSpace apps directory as `provolone-viewer`. In Docker, mount `app/` at `/apps/provolone-viewer` inside the container.
2. If you already use another ResearchSpace app and want its Start and resource pages to take precedence, add `provolone-viewer` to that app’s `plugin.dependencies` in `plugin.properties`. If the PROVOLONE Viewer’s templates continue to override your app’s pages, see the [ResearchSpace storage documentation](https://documentation.researchspace.org/resource/Help:Storage) for how to change the storage order.
3. Restart ResearchSpace so it loads the new app. Then open `/resource/provolone-viewer:Start` on your instance.

If your installation overrides `html-head.hbs`, add a stylesheet link to `/assets/provolone-viewer.css` in that file to load the PROVOLONE Viewer styles.

### Reuse parts of the app

You can use the app’s built-in pages or include only the parts you need in your own ResearchSpace templates.

For example, include `[[> provolone-viewer:startPage]]` on a landing page, `[[> provolone-viewer:ResourceProvenance]]` on a resource page, or `[[> provolone-viewer:PipelineView]]` on a pipeline page. To use just the steps or results on a pipeline page, include `[[> provolone-viewer:PipelineSteps]]` or `[[> provolone-viewer:PipelineResults]]`. If you want a sidebar in your own layout, include `[[> provolone-viewer:ResourceSidebar]]` on a resource page or `[[> provolone-viewer:PipelineSidebar]]` on a pipeline page.

## Load and explore your data

The PROVOLONE Viewer requires the [AAAo ontology](https://www.sari.uzh.ch/en/ordea/aaao.html) to be loaded in ResearchSpace.

1. In ResearchSpace, open **System Settings → Data Import & Download**.
2. Upload [AAAo 2.2](https://github.com/swiss-art-research-net/aaao/blob/main/Serialization/AAAo_v2.2.rdf).
3. Use the same page to upload your PROVOLONE RDF. If your file contains named graphs you want to preserve, select **Keep source named graphs**.

   **Large files.** If your RDF file is large, copy it into the Blazegraph container. Replace `bigFile.ttl` with your file name and `ardeah-components-blazegraph-1` with your container name.

   ```sh
   docker cp bigFile.ttl ardeah-components-blazegraph-1:/blazegraph-data/
   ```

   On the same **Data Import & Download** page in ResearchSpace, open **Load by HTTP/FTP/File URL**. Enter the URL for the file you just copied, for example `file:///blazegraph-data/bigFile.ttl`, then click **Load by URL**.

   [ResearchSpace documentation — Working with Data](https://documentation.researchspace.org/resource/Help:WorkingWithData)

4. **Limit to named graphs** (optional). By default, the provenance views show records from the full repository. To limit them to specific named graphs, add this file in `templates`.

   ```text
   https%3A%2F%2Fprovolone-viewer.swissartresearch.net%2FProvenanceGraphs.html
   ```

   In this file, list one graph IRI per line, enclosed in angle brackets.

   ```text
   <https://example.org/graphs/classification>
   <https://example.org/graphs/measurements>
   ```

   This shows provenance views only for records from the listed named graphs.

5. Return to the Start page. Select a pipeline to inspect its steps and results, or choose **Browse all results** to filter the results by pipeline and open individual resource pages.

### Modelling PROVOLONE data

For help modelling your data, see the [PROVOLONE recipes](https://docs.swissartresearch.net/ordea-report/4_provolone_recipes/) and the [PROVOLONE models on Pletka](https://pletka.io/projects/PRO#tab=models). To generate and validate PROVOLONE RDF for your own pipeline with an AI agent, use the [PROVOLONE Provenance Skill](https://github.com/swiss-art-research-net/provolone-provenance-skill).

## Acknowledgements

Developed by [SARI](https://www.sari.uzh.ch/) (University of Zurich) with partners in the [ARDEAH](https://www.sari.uzh.ch/en/ardeah.html) project. Funded by [swissuniversities](https://www.swissuniversities.ch/).

## License

PROVOLONE Viewer is licensed under the GNU Affero General Public License, version 3 or later. See [LICENSE](LICENSE).

This repository includes material adapted from [ResearchSpace](https://github.com/researchspace/researchspace) for the PROVOLONE Viewer in December 2026.
