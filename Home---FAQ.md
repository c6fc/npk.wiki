Welcome to the NPK wiki!

# Frequently Asked Questions

## What instance type should I run this on?

NPK itself uses a purely event-driven, serverless architecture for the management plane, meaning it doesn't run on an instance. When you run a campaign, NPK provisions GPU-powered instances and runs hashcat for you. There are no instances to maintain for NPK itself.

## Does NPK support Google Cloud/Azure/Alibaba/IBM Cloud/Oracle Cloud/Vast.ai/OpenStack/VMWare Air?

No. NPK is AWS-only.

## The README suggests that I use a dedicated AWS account to deploy NPK. Why is this?

It's best practice to separate any stand-alone services into separate AWS accounts anyway. Given that NPK has no reason to reside alongside other workloads or data, it's a best practice that you should align with. Having a distinct account also makes it easier to monitor costs, be confident about what resources belong to NPK and which belong to other components, and reduces the risk of data compromise if vulnerabilities are found.

You might say that it's inconvenient, especially for testing, but just do it.

## What region should I pick?

You should pick whatever region you'll be running campaigns from most often, or whichever region has the highest GPU instance limit. `us-west-2` tends to be cheapest, which can be a good fall-back if you're not sure. At the end of the day though, doing it wrong will only cost you a few cents per campaign. It's generally not worth stressing about.

## The performance numbers shown the the campaign builder are lower than benchmarks show. What gives?

Hashcat benchmarks show the performance of mask-only attacks. NPK shows wordlist performance numbers by default, but the numbers and calculations will adjust automatically if you select only a mask attack.

