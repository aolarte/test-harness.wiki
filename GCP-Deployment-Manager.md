# Types

## List types (old way)

    gcloud deployment-manager types list

## List types (new way)

    gcloud beta deployment-manager types list --project gcp-types


# Deploy commands

## Deploy

    gcloud deployment-manager deployments create NAME --config X.yaml

## Deploy dry run

    gcloud deployment-manager deployments create NAME --config X.yaml --preview

## Delete deployment

    gcloud deployment-manager deployments delete NAME

# Environment variables

    {% set PROJECT_NUMBER = env["project_number"] %}

[List of variables](https://cloud.google.com/deployment-manager/docs/configuration/templates/use-environment-variables)
