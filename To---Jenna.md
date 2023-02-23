```java
public OrderCreateResponseDto purchase(final Long memberId, final OrderCreateRequestDto orderCreateRequestDto) {

		Order order = orderService.createOrder1(memberId, orderCreateRequestDto);
		final List<OrderItemDto> sortedCartDtoList = orderCreateRequestDto.orderItemDtoList().stream()
			.sorted(Comparator.comparing(OrderItemDto::itemId).thenComparing(OrderItemDto::itemOptionId))
			.toList();
		//lock
		List<OrderItem> orderItemList = lockItemOption(sortedCartDtoList, order);
		//lock finish
		OrderCreateResponseDto res = orderService.saveOrder(order, orderItemList);

		return res;
	}

public interface ItemOptionRepositoryCustom {

	List<ItemOption> findByItemIdListAndIdList(List<OrderItemDto> orderItemDtoList);

	List<ItemOption> findWithItemAndCategoryAndImageByItemIdListAndIdList(List<CartDto> cartDtoList);
}


@RequiredArgsConstructor
public class ItemOptionRepositoryCustomImpl implements ItemOptionRepositoryCustom {

	private final JPAQueryFactory jpaQueryFactory;

	@Override
	public List<ItemOption> findByItemIdListAndIdList(List<OrderItemDto> orderItemDtoList) {
		return jpaQueryFactory.select(itemOption)
			.from(itemOption)
			.join(itemOption.item, item)
			.where(Expressions.list(item.id, itemOption.id).in(searchItemIdAndItemOptionIdIn(orderItemDtoList)))
			.orderBy(item.id.asc(), itemOption.id.asc())
			.fetch();
	}
}


```