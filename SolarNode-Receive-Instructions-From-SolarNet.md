# SolarNode: handling instructions from SolarNet

SolarNet has the ability to include [instructions][SolarUser-queue-instr] in responses it sends to the [SolarIn bulk upload API][bulk-upload-api]. A response from that API that includes an instruction looks like this:

```json
{
  "success" : true,
  "message" : "some message",
  "data" : {
    "datum" : [
      { "id" : "abc" ... },
      ...
    ],
    "instructions" : [
      {
        "topic" : "Mock/Topic",
        "id" : "1",
        "instructionDate" : "2014-01-01 12:00:00.000Z",
        "parameters" : [
          { "name" : "foo", "value" : "bar" }
        ]
      },
      ...
    ]
  }
}
```

SolarNode handles these instructions via an asynchronous process. The process works like this:

 1. SolarNode sends a `POST` request to [SolarIn][bulk-upload-api]
 2. SolarIn responds with a success message, and includes any queued instructions.
 3. SolarNode parses the instructions from the response, turns them into [net.solarnetwork.node.reactor.Instruction][Instruction] objects with a processing state of `Received`, and stores them in [local storage][local-storage] using the [net.solarnetwork.node.reactor.InstructionDao][InstructionDao] API.
 4. A [periodic job][InstructionExecutionJob] [looks for Instruction objects][find-instr-to-process] in local storage that need processing. For each `Instruction` found, it looks for a published [net.solarnetwork.node.reactor.InstructionHandler][InstructionHandler] service that will [accept][accept-instr] and [process][process-instr] the `Instruction`.
 5. If an `Instruction` cannot be processed (e.g. no `InstructionHandler` is available to process it) its processing state is changed to `Declined` state and updated in local storage. Otherwise the processing state is changed to `Completed` if successfully handled, `Executing` if processing will continue, or `Declined` if processing is rejected.

# Instruction acknowledgement

At this point in the process, an instruction from SolarNet will have been handled on SolarNode, but SolarNet does not know what the outcome of the instruction is. The [net.solarnetwork.node.reactor.InstructionAcknowledgementService][InstructionAcknowledgementService] defines an API for informing SolarNet of just that. The [net.solarnetwork.node.upload.bulkjsonwebpost][BulkJsonWebPostUploadService] plug-in provides an implementation of this API. This is the [same service that pushes Datum][pushing-data-bulk-upload] data using the SolarIn API, because that API [accepts instruction status][SolarIn-instr-status] objects as well.

 1. The [net.solarnetwork.node.reactor.simple][reactor-simple] plug-in publishes a [periodic job][reactor-ack-job] that [queries for local Instruction objects][ack-job-query] needing to post their status to SolarNet.
 2. The job uses the `InstructionAcknowledgementService` to [post the acknowledgements][ack-job-post] to SolarNet.
 3. The acknowledged state is persisted on the local `Instruction`.

 # Instruction cleanup

Another periodic job runs and deletes old acknowledged `Instruction` objects from local storage, so they don't accumulate forever.

  [bulk-upload-api]: SolarIn-API#bulk-upload-json-datum
  [SolarUser-queue-instr]: https://github.com/SolarNetwork/solarnetwork/wiki/SolarUser-API#queue-instruction
  [local-storage]: SolarNode-Local-Storage
  [Instruction]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node/src/net/solarnetwork/node/reactor/Instruction.java
  [InstructionDao]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node/src/net/solarnetwork/node/reactor/InstructionDao.java
  [find-instr-to-process]: https://github.com/SolarNetwork/solarnetwork-node/blob/1.4.0/net.solarnetwork.node/src/net/solarnetwork/node/reactor/InstructionExecutionJob.java#L87
  [accept-instr]: https://github.com/SolarNetwork/solarnetwork-node/blob/1.4.0/net.solarnetwork.node/src/net/solarnetwork/node/reactor/InstructionExecutionJob.java#L100
  [process-instr]: https://github.com/SolarNetwork/solarnetwork-node/blob/1.4.0/net.solarnetwork.node/src/net/solarnetwork/node/reactor/InstructionExecutionJob.java#L101
  [InstructionExecutionJob]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node/src/net/solarnetwork/node/reactor/InstructionExecutionJob.java
  [InstructionHandler]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node/src/net/solarnetwork/node/reactor/InstructionHandler.java
  [InstructionAcknowledgementService]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node/src/net/solarnetwork/node/reactor/InstructionAcknowledgementService.java
  [BulkJsonWebPostUploadService]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node.upload.bulkjsonwebpost/src/net/solarnetwork/node/upload/bulkjsonwebpost/BulkJsonWebPostUploadService.java
  [pushing-data-bulk-upload]: SolarNode-Pushing-Data-To-SolarNet#periodic-bulk-data-upload
  [SolarIn-instr-status]: SolarIn-API#instructionstatus
  [reactor-simple]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.reactor.simple
  [InstructionAcknowledgeJob]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node/src/net/solarnetwork/node/reactor/InstructionAcknowledgeJob.java
  [reactor-ack-job]: https://github.com/SolarNetwork/solarnetwork-node/blob/1.4.0/net.solarnetwork.node.reactor.simple/OSGI-INF/blueprint/module.xml#L93
  [ack-job-query]: https://github.com/SolarNetwork/solarnetwork-node/blob/1.4.0/net.solarnetwork.node/src/net/solarnetwork/node/reactor/InstructionAcknowledgeJob.java#L48
  [ack-job-post]: https://github.com/SolarNetwork/solarnetwork-node/blob/1.4.0/net.solarnetwork.node/src/net/solarnetwork/node/reactor/InstructionAcknowledgeJob.java#L50
