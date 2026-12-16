# API roadmap

[Website](https://solintel.org/) · [Market Intelligence](https://app.solintel.org/) · [Network Intelligence](https://app.solintel.org/network/) · [Documentation](https://solintel.org/docs/)

## API and roadmap

Market and Network Intelligence have application read interfaces. A supported external developer API, authentication, quotas, versioned schemas and SDKs remain future work. Advanced AI training, inference and predictive products are not part of the current implementation. No release date or commercial access terms are announced.

## Architecture

Collection records monitored events and market observations with time and provenance. Market Intelligence exposes current observations and evidence. A separate analytical layer derives participant and relationship outcomes, refreshes results incrementally, discovers patterns and maintains validation and signal records. Collection and analysis are distinct responsibilities; delayed updates and incomplete coverage can affect freshness. Public interfaces are read-oriented; internal implementation, credentials and storage are proprietary.
