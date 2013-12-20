[Sample Application](wiki#sample-application)
# Introduction
# Technical Overview
<script src="https://gist.github.com/mynkow/7531899.js?file=projectfile.xml" type="text/javascript"></script>
# Commons
## Bounded Context
## Aggregates
Your aggregates have to be split into two general pieces. The main piece is where the aggregate accepts commands and the second piece is where you store the result of the commands (the state).
Your aggregates have to implement this interface. There is a base class _AggregateRoot<ST>_ which provides basic implementation. Here _ST_ is the type of your [aggregate state class](wiki#iaggregaterootstate).
## Commanding
## Eventing
## Ports
## Projections
# Classes and interfaces you need to know
## IAggregateRoot
#Sample Application