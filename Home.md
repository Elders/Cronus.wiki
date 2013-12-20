[Sample Application](wiki#sample-application)
# Introduction
# Technical Overview
<script src="http://gist-it.appspot.com/https://github.com/NMSD/Cronus/blob/master/src/NMSD.Cronus.Sample.IdentityAndAccess/Users/User.cs">
</script>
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
<script type="text/javascript">
    var GIST_IT_BASE="http://gist-it.appspot.com"
</script>
<script type="text/javascript" src="/assets/jquery.js"></script>
<script type="text/javascript" src="/assets/bootstrap/js/bootstrap.js"></script>
<script type="text/javascript" src="/assets/index.js"></script>
<script type="text/javascript" src="/assets/prettify/prettify.js"></script>
<script type="text/javascript">prettyPrint();</script>